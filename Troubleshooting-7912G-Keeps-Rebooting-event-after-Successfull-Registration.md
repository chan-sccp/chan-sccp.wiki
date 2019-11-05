Symptoms:
----

The 7912G Connects to asterisk and registers successfully. It is then in a working state for a minute (You can call / be called etc). After that minute it restarts and start the registration a new. After some deliberation and looking at a tcpdump we notice the missing Keepalive messages, The phones where never actually sending a keepalive in this period and would timeout, being disconnected and starting over again and again

Resolution:
---
It took quit a bit of work to figure out what whas happening and how to resolve the issue. In the end it turned out that a combination of settings in the gkdefault.cnf / gk[MAC].cnf file caused the 'timeout' issue to appear.

- at the boot, the 7912 looks a lot of files via tftp: "SEP<MAC>.cnf.xml" (where it finds the PBX IP address), "gkdefault", "RINGLIST.XML", etc. It will NOT look for the "gk<mac>"
- at the boot, the 7912 looks for the "gk<mac>" only if it received an authenticated "reset configuration" via config menu, NOT when is was reset via "**#**"

this is confusing, because you have to look at the tftp log with great attention in order to discover this strange behaviour (don't happens with 7940, 7960, 7961, etc.)

> Remark: 
> I guess this was done to fascilitate staged updating, requiring an intermediate version. For example when a firmware upgrade has to go from 1 to 2 and then 4... Where the step in the middle is required. You would be able to put firmware:2 in the gkdefault.cnf and 4 in the gk<mac>.cnf.

- the "gk<mac>" has the same ptag file for SCCP and SIP, but the txt file has to be properly configured
- I had 3 parameters (default) which together caused issue:

~~~
# -----------------------------------------------------------------------------
#   Parameter:  SIPRegInterval
#
#        Type:  Integer  (1 - 86400 seconds)
#
# Description:  Interval between registration renewal
 
SIPRegInterval:60
 
# -----------------------------------------------------------------------------
#   Parameter:  SIPRegInterval2
#
#        Type:  Integer  (1 - 4294967295 seconds)
#
# Description:  Interval between Keep-Alives sent to backup SIP proxies.
#
#        NOTE:  FOR USE WITH CISCO CALL MANAGER ONLY
 
#SIPRegInterval2:60

# ------------------------------------------------------------------------
#   Parameter:  ConnectMode
#
#        Type:  bitmap value
#
# Description:  Connection mode of the protocol used
#
#     Options:   Bit   Values
#               -----  --------------------------------------------------------
#                 0    Send INVITE requests (due to call forwarding, call
#                      transfer, etc.) to the URL specified in the
#                      corresponding header value, i.e. 302's Contact,
#                      Refer-To, etc.
#
#                        *0 = Disable.  INVITE is sent via local proxy.
#                         1 = Enable.  INVITE is sent via specified URL.
#
#                1-3   RESERVED.  Must be set to 0.
#
#                 4    Include +sip.instance=... in REGISTER's Contact:
#                        0 = Disable
#                       *1 = Enable
#
#                5-15  RESERVED.  Must be set to 0.
#
#                 16   Registration Removal Prior To Re-Registration
#                        *0 = Disable
#                         1 = On power up, "Contact: *" is used to remove all
#                             registrations.  On subsequent registration cycles,
#                             "Contact: <CURRENT_SIP_URL>;expires=0" is used.
#
#                 17   RESERVED.  Must be set to 0.
#
#                 18   SIP Proxy Type
#                        *0 = Standard or no SIP proxy
#                         1 = Cisco Call Manager
#
#                 19   IP Ringback and Early Media
#                        *0 = Do not send ringback tone to the caller
#                         1 = Send ring back tone to the caller
#
#                 20   Include "action=proxy" in REGISTER request
#                        *0 = Disable
#                         1 = Enable
#
#                 21   Include "action=redirect" in REGISTER request
#                        *0 = Disable
#                         1 = Enable
#
#                 22   Process "received=" tag in VIA header to automatically
#                      detect if phone is behind a NAT and use specified WAN IP
#                        *0 = Disable
#                         1 = Enable
#
#                 23   RESERVED.  Must be set to 0.
#
#                 24   Include RTP statistics in BYE and 200 response to BYE
#                        *0 = Disable
#                         1 = Enable
#
#               25-31  RESERVED.  Must be set to 0.
#
#               Defaults are marked with *.
#
#        Note:  Setting both bits 20 & 21 is forbidden; setting both to 0
#               causes the phone to not include the "action" parameter in
#               the REGISTER request and leaves it up to the proxy server
#               to decide what action to take.
 
ConnectMode:0x00000010
~~~
[More details](https://www.cisco.com/en/US/docs/voice_ip_comm/cuipph/7905g_7912g/3_3/english/administration/guide/7900alt7.html#wp1010430)

NOTE that the first reginterval is 60, the second (the one for callmanager) is commented, and the "ConnectMode" has the bit #18 set to zero.

After multiple tries of several combinations, it was discovered that the "SIPRegInterval2" for Call Manager, uncommented, don't fix the issue.
Both the "SIPRegInterval" and "SIPRegInterval2" set to 60, cause a delay (more than 60 secs).

This also explains why, when having these values set at 60 and configuring chan-sccp-b sccp.conf:keepalive set to 30, I have would partially work, having less reboots (significatively less, but not totally absent). So we were on our way to finding the solution, but not there yet :-).

Currently working config is:

~~~
#SIPRegInterval:60
#SIPRegInterval2:60
ConnectMode:0x00040010 (or better 0x80040010 according to @stoyanmarinov, See Notes below)
~~~

That solves the issue.

Once those parameters are set, and we run the "cfgfmt" anew, to do the binary conversion, the phones should be reset from menu (and NOT with off/on cycle or "**#**")

SUGGESTION: I've cleaned up the "gk<mac>" txt file from phone specific parameters (line, username, etc.) because they are provided form chan_sccp. So you only need one central gkdefault.cnf file, and you can create symlinks to that file for each phone you have, to create the gk[MAC].cnf, saving some space in your tftp folder, and ease updating later on.

**UPDATE**: I tried the above approach, but couldn't get devices to stop rebooting. Mostly by accident I found out that issuing `sccp reset SEPXXXXXXXXXXXX` followed by `sccp restart SEPXXXXXXXXXXXX` once it gets back seems to, at least temporary fix the issue.

**Note**: Found some documentation about different bits and their meanings at [Cisco website](https://www.cisco.com/en/US/docs/voice_ip_comm/cuipph/7905g_7912g/3_3/english/administration/guide/7900alt7.html). Seems like setting bit 31 (adding 0x80000000 to ConnectMode) makes phones look for SEPMAC.cnf.xml, while having it unset makes them look for the old style SEPMAC.cnf.