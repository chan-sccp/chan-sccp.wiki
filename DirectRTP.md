Setting up Direct RTP
----
You can use [automatic nat detection] and directrtp (directmedia) to keep rtp traffic between phones on a remote site within the remote network. In that case it's not necessary to send the audio traffic back and forth to the pbx, the phones can be made to send the traffic directly between themselves, without the pbx being involved (in regard to media/rtp flow).

Example Setup:


~~~~
[general]
....
bindaddr = 0.0.0.0
deny = 0.0.0.0/0.0.0.0
permit = 10.10.5.0/255.255.255.0
externalip = 101.101.101.5
externalhost = mypbx.dyndns.org
directrtp = on
nat = auto

[SEP00LOCAL1]
...                                   ; deny/permit inherited from general section
direcrtp = on
nat = auto

[SEP00LOCAL2]
...                                   ; deny/permit inherited from general section
direcrtp = on
nat = auto

[SEP00REMOTE1]
...
deny = 0.0.0.0/0.0.0.0                                      ; resets inheritance
permit = 90.10.10.92/255.255.255.255
permit = 192.168.2.0/255.255.255.0
direcrtp = on
nat = auto

[SEP00REMOTE2]
....
deny = 0.0.0.0/0.0.0.0                                      ; resets inheritance
permit = 90.10.10.92/255.255.255.255
permit = 192.168.2.0/255.255.255.0
direcrtp = on
nat = auto
~~~~

In this case rtp(media) will flow directly between :
* SEP00LOCAL1 and SEP00LOCAL2
* SEP00REMOTE1 and SEP00REMOTE2

But not between SEP00LOCAL1 and SEP00REMOTE2. The deny/permit values + directrtp setting determine when directrtp is attempted and allowed. In the case of a Remote to Remote call, both include a permit entry that will allow them to talk directly to one another (both on 192.168.2.0). But because SEP00LOCAL1 does not contain a permit entry for 192.128.2.0 it will be excluded from talking directly to one of the Remote phones, in that case indirectrtp will be used. 

We reused permit/deny to be used for allowingf/denying device registration as well as for the determination when direct rtp (directmedia) is allowed. In the sip driver they opted to seperate these two purposes and added directmediadeny and directmediapermit instead.

When calling a sip device the same rules apply and the sccp:permit will be checked against the sip:directmediapermit  to see if directrtp (directmedia) will be allowed.