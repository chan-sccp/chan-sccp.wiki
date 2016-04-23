The configuration of the chan-sccp-b system is normally handled through a single, monlithic sccp.conf file. While this is a perfectly reasonable way to approach your configuration, you can reduce the complexity of the sccp.conf file by using templates. The chan-sccp-b can use the standard templating methodology available to all Asterisk config files. 

To use templates, start with the basic sccp.conf file. 

~~~~
;=============================================================================
;
; general definitions
;
;=============================================================================
[general]
servername=Asterisk
keepalive=60
debug=none
;debug=rtp
;debug=core,event,device,channel
context=from-internal                ; FreePBX default context
dateFormat=Y-M-D
bindaddr=192.168.0.1                 ; may also be 0.0.0.0, depending on situation
port=2000
allow=ulaw
disallow=all
firstdigittimeout=16
digittimeout=3
autoanswer_ring_time=0
autoanswer_tone=0x32
remotehangup_tone=0x32
transfer_tone=0x32
callwaiting_tone=0x2d
musicclass=default
language=en
deny=0.0.0.0/0.0.0.0
permit=192.168.0.0/255.255.255.0
sccp_tos=0x68
sccp_cos=4
audio_tos=0xB8
audio_cos=6
video_tos=0x88
video_cos=5
echocancel=on
silencesuppression=off
private=off
callanswerorder=oldestfirst
meetme=on
meetme=qxd
regcontext=from-internal                ; context used for dundi dialplan registration

;hotline_enabled=yes                    ; can devices without configuration register
;hotline_context=from-internal-xfer     ; context for hotline
;hotline_extension=501                  ; extension will be dialed on offHook

devicetable=sccpdeviceconfig           ;datebasetable for realtime devices
linetable=sccpline                     ;datebasetable for realtime lines

#include sccp_devices.conf             ; use sccp_devices.conf include file
#include sccp_lines.conf               ; use sccp_lines.conf include file

[softkeydefaults]
type            = softkeyset
onhook          = redial,idivert,gpickup
connected       = hold,endcall,park,select,idivert
onhold          = resume,newcall,endcall,transfer,confrn,select,dirtrfr,idivert
ringin          = answer,endcall,idivert
offhook         = redial,endcall,private,pickup,gpickup,meetme,barge
conntrans       = hold,endcall,transfer,confrn,hold,select,dirtrfr
digitsfoll      = dial,back,endcall
connconf        = hold,endcall,join
ringout         = endcall,transfer,idivert
offhookfeat     = redial,endcall
onhint          = pickup,barge
~~~~
If you don't want to use include files, you can include the content of the device and line files directly in the sccp.conf file. Whether you use separate or consolidated files, you can include a template. The mechanism is simple - define a context that you want to use as a template and mark is with the flag (!).

~~~~ 
[79XX](!)
type=device
keepalive=60
tzoffset=+0
transfer=on
park=on
cfwdall=off
cfwdbusy=off
cfwdnoanswer=off
directed_pickup=on
directed_pickup_context=from-internal
directed_pickup_modeanswer=on
dtmfmode=inband
;nat=on
directrtp=off
earlyrtp=progress
private=off
dndfeature=off
mwilamp=on
mwioncall=off
meetme=on
meetmeopts=qxd          ; options to send the app_meetme application (default "qd" = quiet,dynamic pin)
                        ; Other options (A,a,b,c,C,d,D,E,e,F,i,I,l,L,m,M,o,p,P,q,r,s,S,t,T,w,x,X,1) see app_meetme documentation
softkeyset=softkeydefaults
imageversion=P00308000600
~~~~

The following creates a template called \[7914\] which inherits everything from the \[79XX\] template and changes the imageversion to match the image for the 7914.

~~~~
[7914](!,79XX)
imageverion=S00103020003
~~~~

To use the template, include it in parenthesis after the device name context entry:

~~~~
[SEP001795AE7040](79XX)
description=Front Desk 1
devicetype=7960
addon=7914
button=line,501
button=speeddial,Office 1,510,510@ext-local
button=speeddial,Office 3,513,513@ext-local
button=empty
button=empty
button=empty
button=speeddial,Room 1,581,581@from-internal-custom
button=speeddial,Room 2,582,582@from-internal-custom
button=speeddial,Room 3,583,583@from-internal-custom
button=speeddial,Room 4,584,584@from-internal-custom
button=speeddial,Room 5,585,585@from-internal-custom
button=speeddial,Room 6,586,586@from-internal-custom
button=speeddial,Room 7,587,587@from-internal-custom
button=speeddial,Room 8,588,588@from-internal-custom
button=speeddial,Room 9,589,589@from-internal-custom
button=speeddial,Room 10,590,590@from-internal-custom
button=speeddial,Room 19,599,599@from-internal-custom
button=speeddial,Entry 1,561,561@from-internal-custom
button=speeddial,Entry 2,562,562@from-internal-custom
button=speeddial,Day Mode,*271,*271@timeconditions-toggles
~~~~

Without the template, all of the default information for this phone (a 7960 with a 7914 sidecar) would have to be repeated. If you have one or two phones, it's not a lot to keep track of. If you have 20 or more phones, it can get to be a LOT of information to manage.

In addition to templating the device config, you can template the line configuration:

~~~~
[defaultline](!)
type=line
vmnum=*97
accountcode=501
callgroup=1
pickupgroup=1
context=from-internal
incominglimit=4
transfer=on
musicclass=default
language=en
echocancel=on

[501](defaultline)
id=501
label=Front Desk 1
description=Front Desk 1
mailbox=501
cid_name=Front Desk 1
cid_num=501
trnsfvm=501
regexten=501
~~~~

