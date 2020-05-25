The EE HH70VB is a variant of the Alcatel HH70 router specifically designed for EE 4G mobile broadband. It's official desgination is HH70VB-2XE8GBX. It is a router/modem combo unit. The modem is a Qualcomm MDM9640.

https://shop.ee.co.uk/dongles/pay-monthly-mobile-broadband/4gee-router/details

The router is running a version of OpenWrt 14.07 (Barrier Breaker).

```
DISTRIB_ID="OpenWrt"
DISTRIB_RELEASE="Bleeding Edge"
DISTRIB_REVISION="unknown"
DISTRIB_CODENAME="barrier_breaker"
DISTRIB_TARGET="ipq806x/generic"
DISTRIB_DESCRIPTION="OpenWrt Barrier Breaker unknown"
DISTRIB_TAINTS="no-all busybox override"
```

SSH access was disabled for customers in firmware _HH70_E1_02.00_21_. Leveraging short comings in the backup and restore feature you can overwrite config files within the `/etc/config` path on the router filesystem by crafting your own backup.tar.gz payload and hex editing it in the original configure.bin file. To regain SSH access you can use this to overwrite the existing dropbear config, to enable the dropbear daemon again. Once SSH is present on the router, you can then use this to get to the modem as well.
