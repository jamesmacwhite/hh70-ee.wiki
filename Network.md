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

## Modem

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