SSH access was disabled for EE customers since firmware _HH70_E1_02.00_21_. However leveraging short comings in the backup and restore feature you can overwrite config files within the `/etc/config` path on the router filesystem by crafting your own backup.tar.gz payload and hex editing it into the original configure.bin file from a backup. 

To regain SSH access you can abuse the restore functionality to overwrite the existing dropbear config with your own version that has enable config value set to `1`, to enable the dropbear daemon again.

### `/etc/hotplug.d/button/buttons`

I also discovered an easier way to achieve this after gaining root access to the filesystem through the above method. Alcatel or EE have wrote a button event trigger to enable dropbear! This is achieved by holding the WPS button for 15 or more seconds and then releasing it. The script below checks for the button pressed (WPS) and the duration it has been held for. If these conditions are met, the dropbear config is modified and the daemon started without rebooting.

```
#!/bin/sh
logger the button was $BUTTON and the action was $ACTION the time is $SEEN

if [ "$BUTTON" = "wps" -a "$ACTION" = "released" -a "$SEEN" -ge 15 ];then
  logger enable dropbear the time is $SEEN
  uci set dropbear.@dropbear[0].enable='1'
  /etc/init.d/dropbear start
fi
```

The timing is key as the duration must be a minimum of 15 seconds to trigger this event. Using a timer app or digital clock that counts live seconds will help you hold the WPS button for the right length of time. You can however hold it for longer than 15 seconds and this will also enable SSH as the condition is greater than or equal to 15.

The uci set command doesn't actually change the config because the script is missing `uci commit dropbear` to apply the change to the dropbear config, however as the service itself is started this is less of a problem and you can the go ahead and enable it permanently once you've done the button press sequence.

Because the default SSH login credentials are well known it would be recommended to not have SSH permanently enabled, or alternatively use public key authentication and disable password authentication entirely.