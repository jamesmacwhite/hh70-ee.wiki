
### IPv4 DNS64 resolvers

These were found configured on the modem in `/var/run/resolv.conf`

```
109.249.185.228
109.249.185.229
```

In addition, `109.249.185.230` and `109.249.185.231` also appear to be working DNS resolvers.

### IPv6 DNS64 resolvers

Through IPv6 autoconfiguration, the following IPv6 DNS servers are provided to clients.

```
2a01:4c8:f000:1::1
2a01:4c8:f000:1::2
```

**Note:** These are DNS64 resolvers and will return a NAT64 address when a domain does not have an AAAA record configured.

Both IPv4 and IPv6 DNS resolvers will only work within the EE network. Querying these DNS servers outside of EE will fail as is common with various ISP DNS servers.
