If you experience random phone sending an Unregister at random moments during the day, you might have a slight issue with packet timing on your network. 

The cisco phones keep track of the amount of time it takes the server to respond to a KeepAlive. When they notice a higher level of fluctuation between these responds time they will send an Unregister and Register shortly after, you can read more about it [in this paper](http://www.cisco.com/c/en/us/support/docs/collaboration-endpoints/unified-ip-phone-7900-series/200410-Troubleshoot-IP-Phone-Unregistration-A.html).

You can switch on 'Delayed Failover' behaviour in SEPXXXXXXXXXX.cnf.xml:
```
<vendorConfig>
    ...
    <detectCMConnectionFailure>1</detectCMConnectionFailure>
    ...
</vendorConfig>
```
Where '0' means Normal behaviour (described above), and '1' means 'Delayed Detection'. With delayed detection the phones will no longer monitor the responds times, but instead wait for 3 consecutive 'KeepAlive' misses, before sending an Unregister. 

This setting can be useful for phones registering over VPN / WAN or Wireless Phone with spotty coverage. 

Note: If you experience this type of issues on your LAN it is is recommended to check your QOS Settings and review your packet delivery times, before switching to 'Delayed Detection'.