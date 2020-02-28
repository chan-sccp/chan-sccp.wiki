*Q*. How to Debug chan-sccp
---
*A*. Have a look at [[SCCP-Debugging]] for a detailed description of how to use `sccp debug`.

*Q*. Can't dial-in or dial-out of an SCCP Phone
----
*A*. Check the context which has been set in the `sccp.conf` or realtime tables. Please make sure you have a corresponding context in your dialplan (`extensions.conf` / `extenstions.ael`). You can also change the `sccp.conf` context(s) to a context you already use in your dialplan (like default / from-internal-users).

*Q*. No audio when calling or being called
----
*A*. Normally this comes down to the need for in-direct rtp traffic, because there is a firewall between your phones which is performing Network Address Translations (NAT). You can check this via: <http://www.amibehindnat.com>. Simple solution: Turn `directrtp=off` in your `sccp.conf` or realtime tables and try again.

Also check your settings for `sccp.conf`: `externip` and `localnet`. In `sccp.conf` your can set the bindaddr to the actual ip-address of the asterisk PBX, but you can also leave it set to 0.0.0.0 if you are on a multihomes system (system with multiple network cards). In `rtp.conf` you can make the block of used rtp port smaller and forward this whole block of UDP ports to your asterisk box.

Since V4.2 we have re-added support for DirectRTP which can even be used when 1 or more firewalls are on the route to the endpoint. The SCCP Protocol has a small advantage in comparison to other voip protocol being based on TCP, allowing us to update the remote end without NAT trouble normally related to RTP/UDP VOIP traffic. See: [DirectRTP]

Read more here: [Troubles using VOIP and SCCP through a Firewall (NAT)]

*Q*. No DMTF at all
----
*A*. Set `directrtp=off` in your `sccp.conf` or realtime tables and give it another try. Remember to set RFC2833 in any of the connecting channel drivers.
Also See: [DirectRTP]

*Q*. No DMTF during calls
----
*A*. Set `earlyrtp=on`, progress or ringout in your `sccp.conf` or realtime tables and try again.

*Q*. How do i report an Issue or Problem i have
----
*A*. You can find detailed information about reporting problems/issues here: [Reporting Bugs]. Please do set you debug levels according to the issue you have. Otherwise we have to wade through piles of uninformative messages to get to the correct location. And try to describe you issue as exact as possible.

*Q*. How to get G722 Codec on Java Phones
----
*A*. in your cnf.xml file, add '<g722CodecSupport>2</g722CodecSupport>' to the vendorConfig, commonConfig or enterpriseConfig sections. And set/add '<advertiseG722Codec>1</advertiseG722Codec>' to the device section. See: [[G722 Codec]]

[Troubleshooting Hardware](Troubleshooting-Hardware)
===============