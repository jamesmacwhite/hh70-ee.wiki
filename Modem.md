The Qualcomm MDM9640 portion is accessible through either `192.168.225.1` or the IPv4 address displayed in the web interface, for the 4GEE Home Router this is usually an IPv4 address of `19.x.x.x` when using IPv4 and IPv4v6 mode.

There are specific firewall preventing connections on services like SSH and telnet on `192.168.225.1`, but you can either connect to the modem by logging into the 4GEE Home Router itself first or just directly connecting to the `19.x.x.x` modem IP.

Below are nmap scans of the two IP addresses with the default firewall rules in place, note the filtered state with `192.168.225.1`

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