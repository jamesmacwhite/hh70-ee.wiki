### root user

```
Username: root
Password: oelinux123
```

These credentials are also the same for accessing the modem side. This was originally discovered in the `core_app` binary where there are several `sshpass` calls to the modem IP with the same password.

```
root@4gee-home-router:~/.ssh# strings /usr/bin/core_app | grep 'oelinux123'
sshpass -p oelinux123 scp root@192.168.225.1:%s %s
sshpass -p oelinux123 scp %s root@192.168.225.1:%s
```

There is also a reference to the _oelinux123_ password in `/rom/sbin/module_execute`

```
#! /bin/ash

if [ -f /root/.ssh/know_hosts ];then
        rm /root/.ssh/know_hosts
fi

sshpass -p oelinux123 ssh -y root@192.168.225.1 $1
```

### admin user

```
Username: admin
Password: admin
```