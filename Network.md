## Router

### netstat

```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 192.168.1.1:80          0.0.0.0:*               LISTEN      8343/webs
tcp        0      0 0.0.0.0:53              0.0.0.0:*               LISTEN      1624/dnsmasq
tcp        0      0 192.168.1.1:22          0.0.0.0:*               LISTEN      9102/dropbear
tcp        0      0 :::53                   :::*                    LISTEN      1624/dnsmasq
tcp        0      0 2a01:4c8:xxx:xxxx:xxxx:xxx:xxx:xxx:22 :::*                    LISTEN      9102/dropbear
udp        0      0 0.0.0.0:53              0.0.0.0:*                           1624/dnsmasq
udp        0      0 0.0.0.0:67              0.0.0.0:*                           1624/dnsmasq
udp        0      0 :::546                  :::*                                1019/odhcp6c
udp        0      0 :::547                  :::*                                8144/odhcpd
udp        0      0 :::53                   :::*                                1624/dnsmasq
```

### Firewall

Interestingly, the firewall rules present blocks direct access to services like ssh or telnet when the modem IP (192.168.225.1) is the destination. Although, this is some what pointless, as the modem can also be accessed from the IPv4 address displayed in the web interface e.g. 19.64.60.239. The 4GEE Home Router always assigns an IP to the modem side in the 19.0.0.0 range, which some what confused me at first because that IP space is publicly routable.

```
config defaults
	option syn_flood '1'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'REJECT'
	option disabled '0'

config zone
	option name 'lan'
	list network 'lan'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'ACCEPT'

config zone
	option name 'wan'
	list network 'wan'
	list network 'wan2'
	list network 'wan6'
	option input 'REJECT'
	option output 'ACCEPT'
	option forward 'REJECT'
	option masq '1'
	option mtu_fix '1'

config forwarding
	option src 'lan'
	option dest 'wan'

config rule
	option name 'Allow-DHCP-Renew'
	option src 'wan'
	option proto 'udp'
	option dest_port '68'
	option target 'ACCEPT'
	option family 'ipv4'

config rule
	option name 'Allow-Ping'
	option src 'wan'
	option proto 'icmp'
	option icmp_type 'echo-request'
	option family 'ipv4'
	option target 'ACCEPT'
	option enabled '0'

config rule
	option name 'Allow-DHCPv6'
	option src 'wan'
	option proto 'udp'
	option src_ip 'fe80::/10'
	option src_port '547'
	option dest_ip 'fe80::/10'
	option dest_port '546'
	option family 'ipv6'
	option target 'ACCEPT'

config rule
	option name 'Allow-ICMPv6-Input'
	option src 'wan'
	option proto 'icmp'
	list icmp_type 'echo-request'
	list icmp_type 'echo-reply'
	list icmp_type 'destination-unreachable'
	list icmp_type 'packet-too-big'
	list icmp_type 'time-exceeded'
	list icmp_type 'bad-header'
	list icmp_type 'unknown-header-type'
	list icmp_type 'router-solicitation'
	list icmp_type 'neighbour-solicitation'
	list icmp_type 'router-advertisement'
	list icmp_type 'neighbour-advertisement'
	option limit '1000/sec'
	option family 'ipv6'
	option target 'ACCEPT'

config rule
	option name 'Allow-ICMPv6-Forward'
	option src 'wan'
	option dest '*'
	option proto 'icmp'
	list icmp_type 'echo-request'
	list icmp_type 'echo-reply'
	list icmp_type 'destination-unreachable'
	list icmp_type 'packet-too-big'
	list icmp_type 'time-exceeded'
	list icmp_type 'bad-header'
	list icmp_type 'unknown-header-type'
	option limit '1000/sec'
	option family 'ipv6'
	option target 'ACCEPT'

config rule
	option name 'Disable-dhcp-Forward'
	option src 'lan'
	option dest 'wan'
	option proto 'udp'
	option dest_port '67'
	option target 'DROP'
	option family 'ipv4'

config include
	option path '/etc/firewall.user'

config rule
	option name 'drop-samba138-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'udp'
	option dest_ip '192.168.225.1'
	option dest_port '138'
	option target 'DROP'
	option family 'ipv4'
	option enabled '0'

config rule
	option name 'drop-samba139-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '139'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-samba389-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '389'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-samba445-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '445'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-ssh-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '22'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-telnet-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '23'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-nc8888-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '8888'
	option target 'DROP'
	option family 'ipv4'

config rule
	option name 'drop-core_app2016-forward'
	option src 'lan'
	option dest 'wan'
	option proto 'tcp'
	option dest_ip '192.168.225.1'
	option dest_port '2016'
	option target 'DROP'
	option family 'ipv4'	

config include 'miniupnpd'
	option type 'script'
	option path '/usr/share/miniupnpd/firewall.include'
	option family 'ipv4'
	option reload '1'
```

## Modem

### nmap scans

```
root@linksys-wrt3200acm:~# nmap -sT -v 192.168.225.1
Starting Nmap 7.70 ( https://nmap.org ) at 2020-05-25 09:33 BST
Initiating Ping Scan at 09:33
Scanning 192.168.225.1 [4 ports]
Completed Ping Scan at 09:33, 0.25s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 09:33
Completed Parallel DNS resolution of 1 host. at 09:33, 0.00s elapsed
Initiating Connect Scan at 09:33
Scanning 192.168.225.1 [1000 ports]
Discovered open port 80/tcp on 192.168.225.1
Discovered open port 53/tcp on 192.168.225.1
Completed Connect Scan at 09:33, 1.39s elapsed (1000 total ports)
Nmap scan report for 192.168.225.1
Host is up (0.020s latency).
Not shown: 990 closed ports
PORT     STATE    SERVICE
22/tcp   filtered ssh
23/tcp   filtered telnet
53/tcp   open     domain
80/tcp   open     http
139/tcp  filtered netbios-ssn
389/tcp  filtered ldap
445/tcp  filtered microsoft-ds
5555/tcp filtered freeciv
7777/tcp filtered cbt
8888/tcp filtered sun-answerbook
```

```
root@linksys-wrt3200acm:~# nmap -sT -v 19.64.60.239
Starting Nmap 7.70 ( https://nmap.org ) at 2020-05-25 09:36 BST
Initiating Ping Scan at 09:36
Scanning 19.64.60.239 [4 ports]
Completed Ping Scan at 09:36, 0.26s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 09:36
Completed Parallel DNS resolution of 1 host. at 09:36, 0.13s elapsed
Initiating Connect Scan at 09:36
Scanning 19.64.60.239 [1000 ports]
Discovered open port 445/tcp on 19.64.60.239
Discovered open port 22/tcp on 19.64.60.239
Discovered open port 23/tcp on 19.64.60.239
Discovered open port 80/tcp on 19.64.60.239
Discovered open port 139/tcp on 19.64.60.239
Completed Connect Scan at 09:36, 1.54s elapsed (1000 total ports)
Nmap scan report for 19.64.60.239
Host is up (0.020s latency).
Not shown: 993 closed ports
PORT     STATE    SERVICE
22/tcp   open     ssh
23/tcp   open     telnet
80/tcp   open     http
139/tcp  open     netbios-ssn
445/tcp  open     microsoft-ds
5555/tcp filtered freeciv
7777/tcp filtered cbt
```

### netstat

```
root@mdm9640:~# netstat -tulpen
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:139             0.0.0.0:*               LISTEN      554/smbd
tcp        0      0 127.0.0.1:5037          0.0.0.0:*               LISTEN      189/adbd
tcp       33      0 0.0.0.0:80              0.0.0.0:*               LISTEN      1335/webs
tcp        0      0 0.0.0.0:5555            0.0.0.0:*               LISTEN      189/adbd
tcp        0      0 192.168.225.1:53        0.0.0.0:*               LISTEN      2738/dnsmasq
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      507/sshd
tcp        0      0 192.168.225.1:8888      0.0.0.0:*               LISTEN      7781/nc
tcp        0      0 0.0.0.0:445             0.0.0.0:*               LISTEN      554/smbd
tcp        0      0 0.0.0.0:2016            0.0.0.0:*               LISTEN      1103/core_app
tcp        0      0 192.168.225.1:7777      0.0.0.0:*               LISTEN      694/qmi_ip_multicli
tcp        0      0 fe80::dc5e:e1ff:fe65:5854:53 :::*                    LISTEN      2738/dnsmasq
tcp        0      0 :::22                   :::*                    LISTEN      507/sshd
tcp        0      0 :::23                   :::*                    LISTEN      655/telnetd
udp        0      0 192.168.225.1:53        0.0.0.0:*                           2738/dnsmasq
udp        0      0 0.0.0.0:67              0.0.0.0:*                           2738/dnsmasq
udp        0      0 192.168.225.1:7755      0.0.0.0:*                           694/qmi_ip_multicli
udp        0      0 192.168.225.1:7755      0.0.0.0:*                           694/qmi_ip_multicli
udp        0      0 192.168.225.1:7755      0.0.0.0:*                           677/eMBMs_Tunneling
udp        0      0 169.254.3.255:137       0.0.0.0:*                           558/nmbd
udp        0      0 169.254.3.1:137         0.0.0.0:*                           558/nmbd
udp        0      0 192.168.225.255:137     0.0.0.0:*                           558/nmbd
udp        0      0 192.168.225.1:137       0.0.0.0:*                           558/nmbd
udp        0      0 0.0.0.0:137             0.0.0.0:*                           558/nmbd
udp        0      0 169.254.3.255:138       0.0.0.0:*                           558/nmbd
udp        0      0 169.254.3.1:138         0.0.0.0:*                           558/nmbd
udp        0      0 192.168.225.255:138     0.0.0.0:*                           558/nmbd
udp        0      0 192.168.225.1:138       0.0.0.0:*                           558/nmbd
udp        0      0 0.0.0.0:138             0.0.0.0:*                           558/nmbd
udp        0      0 fe80::dc5e:e1ff:fe65:5854:53 :::*                                2738/dnsmasq
```