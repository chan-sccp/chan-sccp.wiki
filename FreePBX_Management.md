There is now a management page for SCCP phones. The SCCP Manager page is maintained at https://github.com/PhantomVl/sccp_manager and supports current versions of both Asterisk and FreePBX. The software updates both the configuration files and the real-time database.

The sccp.conf file follows the standard Asterisk semantics, so you can split the sccp.conf file into "logical" pieces, but there is little pressure to do that at this time. The only advantage of dividing the files is to separate "device" configuration information from "line" configuration information.

Here is a sample "sccp.conf" file for Version 4.0.  It is broken up into three pieces - the general information (server-level definitions), the "device" information (information about the particular phones), and the "line" information (information that pertains to Asterisk and the connection to the dialplans and extensions).  Remember, you can put all three of these files together into a single config file (called simply "sccp.conf") or split them.  It's all the same to the channel-driver.

<pre>
;=============================================================================
;
; general definitions
;
;=============================================================================
[general]
servername=pbx.yourhouse.com
keepalive=60
;debug=core,event,device,channel
debug=none
context=from-internal-xfer
dateFormat=D.M.Y
bindaddr=0.0.0.0
port=2000
disallow=all
allow=alaw
allow=ulaw
allow=g729
firstdigittimeout=16
digittimeout=5
autoanswer_ring_time=0
autoanswer_tone=0x32
remotehangup_tone=0x32
transfer_tone=0x32
callwaiting_tone=0x2d
musicclass=default
language=en
deny=0.0.0.0/0.0.0.0
permit=192.168.0.0/255.255.0.0    ; This permit allows the phones in the local network (only) 
                                  ; to connect.  Adjust to meet the needs of your network.
dnd=on
sccp_tos=0x68
sccp_cos=4
audio_tos=0xB8
audio_cos=6
video_tos=0x88
video_cos=5
echocancel=on
silencesuppression=off
trustphoneip=no
private=on
callanswerorder=oldestfirst
meetme=on
meetmeopts=qxd   ; options to send the app_meetme application (default "qd" = quiet,dynamic pin)
                 ; Other options (A,a,b,c,C,d,D,E,e,F,i,I,l,L,m,M,o,p,P,q,r,s,S,t,T,w,x,X,1) see app_meetme documentation
regcontext=dundi-e164-customers        ; context used for dundi dialplan registration

;hotline_enabled=yes            ; can devices without configuration register
;hotline_context=from-internal  ; context for hotline
;hotline_extension=501          ; extension will be dialed on offHook

devicetable=sccpdevice          ;datebasetable for realtime devices
linetable=sccpline              ;datebasetable for realtime lines

#include sccp_devices.conf      ; include device info
#include sccp_lines.conf        ; include line info

[no-CFW-softkeys]
type            = softkeyset
onhook          = redial,idivert,dnd
connected       = hold,endcall,park,select,idivert
onhold          = resume,newcall,endcall,transfer,confrn,select,dirtrfr,idivert
ringin          = answer,endcall,idivert
offhook         = redial,endcall,private,pickup,gpickup,meetme,barge
conntrans       = hold,endcall,transfer,confrn,park,select,dirtrfr
digitsfoll      = dial,back,endcall
connconf        = hold,endcall,join
ringout         = endcall,transfer,idivert
offhookfeat     = redial,endcall
onhint          = pickup,barge
</pre>

In our three part example, the file that manages the device definitions is called "sccp_devices.conf" and an excerpt is included.  You will need one of these [SEP...] entries for each SCCP device in your network. This SCCP Identifier is how the instruments download their button configuration.

<pre>
[SEP0003G3GE7G30]
description=Office
type=device
devicetype=7960
addon=7914
button=line,510
button=speeddial,Bedroom,511,511@ext-local
button=speeddial,Kitchen,512,512@ext-local
button=speeddial,Down Office,513,513@ext-local
button=speeddial,Phone 514,514,514@ext-local
button=speeddial,Parking Lot,70,71@park-hints
button=speeddial,House Phone,501,501@ext-local
button=speeddial,Phone 505,505,505@ext-local
button=speeddial,Phone 516,516,516@ext-local
button=speeddial,Phone 517,517,517@ext-local
button=speeddial,Phone 518,518,518@ext-local
button=speeddial,Phone 519,519,519@ext-local
button=speeddial,Phone 520,520,520@ext-local
button=speeddial,Phone 521,521,521@ext-local
button=speeddial,Phone 522,522,522@ext-local
button=speeddial,Phone 523,523,523@ext-local
button=speeddial,Phone 524,524,524@ext-local
button=speeddial,Phone 525,525,525@ext-local
button=speeddial,Phone 526,526,526@ext-local
button=speeddial,Day Mode,*271,*271@timeconditions-toggles
imageversion=P00308000600
deny=0.0.0.0/0.0.0.0
permit=192.168.0.0/255.255.255.0
keepalive=60
tzoffset=+0
transfer=on
park=on
cfwdall=off
cfwdbusy=off
cfwdnoanswer=off
pickupexten=off
pickupcontext=from-internal
pickupmodeanswer=on
dtmfmode=inband
trustphoneip=no
nat=on
directrtp=on
earlyrtp=dial
private=on
mwilamp=on
mwioncall=off
softkeyset=no-CFW-softkeys
</pre>

In general, you should have only as many "button=line..." entries as you need to support your outbound calling.  In most applications, each instrument will only have a single number assigned.  The extension number in the "button=line" should correspond to an extension (or line, in SCCP terms) in the "sccp.conf" (or "sccp_lines.conf") file.  

The rest of the "button=speeddial..." entries are for BLF.  The speeddial entry takes three additional arguments - the line name, the number to dial when that number is pushed, and the "hint" to watch for activity.  These entries can point to anything in the server.  Our example above watches the "Day/Night" mode of the server and toggles it on or off. 

For an empty line button, simply include "button=empty" for the button line.  Nothing will be assigned to that button.

The entries "directrtp=" and "earlyrtp=" should be looked at if you run into problems with one-way audio.  Of course, there are a lot of other places that you need to inspect as well, but if you are only having RTP problems with your SCCP phones, these entries may be changed.

The following options all pertain to the operation of the specific line, regardless of the device they will be used on.  This last piece, called "sccp_lines.conf" (in our three piece example) includes the operational line definition of the channel SCCP/510. Note that this file contains the definitions for the extensions in the."SCCP Setup" section above. 

<pre>
[510]
id=510
type=line
label=Office
description=Office 7960+7914
mailbox=510
vmnum=*97
cid_name=Caller ID
cid_num=510
accountcode=501
callgroup=1
pickupgroup=1
context=from-internal
incominglimit=1
transfer=on
meetmenum=70
trnsfvm=510
musicclass=default
language=en
echocancel=on
regexten=510
silencesuppression=off
</pre>

The sccp.conf file (or fileset) also supports templating.  If you have several devices or lines that are almost identical, you can use the standard Asterisk templating syntax.

<pre>
[79xx](!)             ; this is a template definition for the 79xx series phone.
type=device
keepalive=60
tzoffset=+0
transfer=on
park=on
cfwdall=off
cfwdbusy=off
cfwdnoanswer=off
pickupexten=off
pickupcontext=from-internal-xfer
pickupmodeanswer=on
dtmfmode=inband
trustphoneip=no
nat=on
directrtp=on
earlyrtp=dial
private=on
mwilamp=on
mwioncall=off

[7914](!,79XX)                        ; This is a template called 7914 that inherits all of the 79XX stuff.
devicetype=7914
imageversion=S00105000300

[7960](!,79XX)
devicetype=7960
imageversion=P00308000600

[SEP001122334455](7914)
description = Office Phone
deny=0.0.0.0/0.0.0.0
permit=192.168.1.129/255.255.255.255
button=line,510
button=speeddial,Bedroom,511,511@ext-local
button=speeddial,Kitchen,512,512@ext-local
button=speeddial,Down Office,513,513@ext-local
button=speeddial,Phone 514,514,514@ext-local
button=speeddial,Parking Lot,70,71@park-hints
button=speeddial,House Phone,501,501@ext-local
button=speeddial,Phone 505,505,505@ext-local
button=speeddial,Phone 516,516,516@ext-local
button=speeddial,Phone 517,517,517@ext-local
button=speeddial,Phone 518,518,518@ext-local
button=speeddial,Phone 519,519,519@ext-local
button=speeddial,Phone 520,520,520@ext-local
button=speeddial,Phone 521,521,521@ext-local
button=speeddial,Phone 522,522,522@ext-local
button=speeddial,Phone 523,523,523@ext-local
button=speeddial,Phone 524,524,524@ext-local
button=speeddial,Phone 525,525,525@ext-local
button=speeddial,Phone 526,526,526@ext-local
button=speeddial,Day Mode,*271,*271@timeconditions-toggles
deny=0.0.0.0/0.0.0.0
permit=192.168.1.125/255.255.255.255
softkeys=no-CFW-softkeys

[SEP001122334454](7960)
description = Office Phone
deny=0.0.0.0/0.0.0.0
permit=192.168.1.129/255.255.255.255
button=line,511
button=speeddial,Office,510,510@ext-local
button=speeddial,Kitchen,512,512@ext-local
button=speeddial,Down Office,513,513@ext-local
button=speeddial,Parking Lot,70,71@park-hints
button=speeddial,Day Mode,*271,*271@timeconditions-toggles
deny=0.0.0.0/0.0.0.0
permit=192.168.1.126/255.255.255.255
;softkeys=                                                 ; use the system default softkeys
</pre>

Each config entry builds on the ones marked with (!), which defines a template.  Specific elements (like the SEP... element) use these templates for their defaults and either override the defaults, or set entries that don't make sense in a template like "button=" and "description=" lines.
