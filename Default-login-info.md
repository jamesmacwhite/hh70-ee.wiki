### root user

```
Username: root
Password: oelinux123
```

This is also the same for accessing the modem. This was originally discovered in the `core_app` binary:

```
root@4gee-home-router:/# strings /usr/bin/core_app | grep '192.168.225.1'
192.168.225.1
sshpass -p oelinux123 scp root@192.168.225.1:%s %s
sshpass -p oelinux123 scp %s root@192.168.225.1:%s
```

There is also a reference to the oelinux123 password in the `/rom/sbin/module_execute`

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