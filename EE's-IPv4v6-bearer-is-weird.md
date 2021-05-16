True story. EE has a IPv4v6 bearer APN which should in theory provide dual stack connectivity, however this isn't quite true in some cases. On a modern mobile device with IPv6 support, it should work fine, if you start going outside the typical use cases you can come across some interesting finds. If any EE network engineers or the man himself Nick Heatley sees this, please get in touch and explain this weirdness with your network. THANKS!

Quick summary of the available bearer options:

* IPv4 - Heard you like NAT, so EE added more NAT to your NAT. (CGNAT)
* IPv4v6 - Apparently dual stack, but not all the time. Read more below.
* IPv6 - If you are an edge lord. Break your connectivity to most of the internet for lolz

EE uses 464XLAT and NAT64. EE's own 4GEE Home Router defaults to this APN configuration but it doesn't allocate any IPv6 address, right... You can force having IPv6 under this configuration by disconnecting from the network setting the APN to IPv6 only and reconnect, then disconnect again and set the APN back to IPv4v6 then connect back to the network one last time and you'll get an IPv6 address in addition to normal IPv4. I am not sure however if this is intended behaviour. It does however allow you have IPv4 connectivity without NAT64, as in you can directly ping and tracert with native IPv4 albeit with CGNAT alongside IPv6. So yeah... I tried this with another modem that's not EE provided and found IPv4v6 did not allow native IPv4 to work simultaneously. The main issue was any IPv4 site needed to be resolved by the EE DNS64 resolvers to provide a "fake IPv6 address", otherwise it won't work. There have been other reports of IPv4v6 not working as expected with the dual stack APN properly on modems that aren't from EE themselves. I dropped over £100 on a Netgear LB2120 to find this out.

Connecting to the 4GEE Home Router over WiFi, removing any bespoke VLAN or WAN failover configuration I use, so it's just the EE device in the path. We can see DNS64 in play. 

Firstly someone at EE should set a proper reverse DNS record for their DNS resolvers, seems lazy.

```
Server:  UnKnown
Address:  2a01:4c8:f000:1::1

Non-authoritative answer:
Name:    ee.co.uk
Addresses:  64:ff9b::2d3c:4117
          64:ff9b::2d3c:4817
          45.60.72.23
          45.60.65.23
```

Wait, ee.co.uk doesn't have AAAA records?! Lol, pretty bad when you can't have your own website available over IPv6 and it has to be translated to a NAT64 address BY YOUR OWN NETWORK.

However, at least with the EE modem, I can ping the normal IPv4 addresses and do a traceroute still, if even it prefers the NAT64 address by default. WUT.

```
Tracing route to 45.60.72.23 over a maximum of 30 hops

  1     2 ms     2 ms     1 ms  192.168.3.1
  2     4 ms     4 ms     3 ms  MDM9640 [192.168.225.1]
  3     *        *        *     Request timed out.
  4    55 ms    36 ms    37 ms  10.248.27.165
  5    24 ms    23 ms    20 ms  10.247.85.173
  6     *        *        *     Request timed out.
  7    20 ms    19 ms    29 ms  10.247.85.113
  8    24 ms    23 ms    20 ms  10.247.85.178
  9    42 ms    58 ms    27 ms  87.237.20.150
 10    65 ms    41 ms    77 ms  87.237.20.71
 11    47 ms    27 ms    25 ms  195.66.226.47
 12    26 ms    26 ms    27 ms  45.60.72.23
```

So yeah... The IPv4v6 bearer seems to behave differently on their own modem devices while other modems just break with IPv4 literals and pings.

Conclusion. Use caution when using a third party modem with EE and the mobile network. Bridge mode is essentially pointless due to CGNAT anyway.
