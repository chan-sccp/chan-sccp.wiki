Installation
============
The installation of Chan-SCCP-B from source has been simplified to the point that the preferred method is always installation from source. Chan-SCCP Versions since 4.1 automatically take into account the various versions of Asterisk and install correctly based on that.

> ***Note: Centos 5 / 6***
> 
> - - - 
> You have to update the compiler suite on your system before compiling chan-sccp-b. Gcc >= 4.4 is required. 
> Follow the instructions on [Update Compiler - Devtools on CentOS](Update Compiler - Devtools on CentOS)
> If you skip this step, you will experience problems with both asterisk as well as chan-sccp-b !

Source Based Installation
-------------------------
The first step in the source install is downloading the source for the latest stable release or from SVN.
Get the tar file or SVN files you need and place them in the source directory with the root of the Asterisk source directory. For most installations, the base directory for installation will be /usr/src. The script below will help you by downloading the most recent SVN source tree and copying it into the current directory, then linking it to 'chan-sccp-b'.

<pre>
#!/bin/sh
#
revision=`svn info https://svn.code.sf.net/p/chan-sccp-b/code |grep "Revision"|awk '{print $2}'`
echo "SVN Checkout of Trunk revision: $revision..."
svn checkout svn://svn.code.sf.net/p/chan-sccp-b/code/trunk chan-sccp-b-$revision
ln -sf chan-sccp-b-$revision chan-sccp-b-trunk
</pre>

Other than that, follow the "Quick Installation" instructions below.  You may also want to recompile the Asterisk sources from time to time to make sure that the libraries associated with the Asterisk source are maintained.

Quick Installation
------------------
Installing Chan-SCCP-B on FreePBX derivative systems is quite simple.  The general instructions are:
- download the source for chan-sccp-b that corresponds to your version of Asterisk, un-tar it, 
- 'cd' into the source directory, then run 'make clean; ./configure; make ; make install'.  
- edit the /etc/asterisk/modules.conf file.  Add 'noload chan_skinny' and 'load chan_sccp'.
- build a sccp.conf config file.

SCCP Setup
==========
In the source, you will find a 'contrib/' directory. In there, you will find a file called 'sccp.freepbx.conf'. Use this as a starting point. 
- Copy this file using "cp sccp.freepbx.conf /etc/asterisk/sccp.conf". 
- Change the lines with "context = sccp" in sccp.conf with "context = from-internal-xfer".  
- If you use "*65 - report your extension" from the phones, you will need to choose "context = from-internal".

In addition to changing the context in the sccp.conf file, you need to add the extensions you will be using FreePBX.  First, log into the adminstration page in FreePBX and go to the "extensions" page.

Here, you want to add a new extension of "Custom (other)" type.

All of the entries here are self-explanatory and are exactly the same as the SIP or DAHDI entries, with one exception.

The entry marked "This device uses custom technology" should be filled in with "SCCP/XXX" where "XXX" is your extension number.  This extension number must match one of the numbers in the "line" definition section of the sccp.conf file.  Unlike SIP, there is no "secret" for this line nor is there a need for one.  Only an SCCP device can connect to this line definition, and the sccp.conf file has IP-based deny and allow rules to limit this to a single device and a single IP address (if required).

Once there is an SCCP specific Extensions page, there may be other elements that need to be added to this section.

Dialplan
========
Making dialplan changes to support SCCP is no different than making dialplan changes for any other type of phone.  

SCCP can use existing dialplan elements for functions that it needs.  For example, you can use the default diaplan contexts "from-internal" and "from-internal-xfer" in the "sccp.conf" to make chan-sccp-b compatible with the default dialplan delivered with FreePBX based solutions.  Some people advocate "from-internal" (because it is commonly used by other channel drivers), but this includes several macros that are not required for SCCP operation.  The "...-xfer" context works faster and is more likely to be trouble-free.

One important FreePBX specific item is the files that can be modified by hand. When making updates to the dialplans, be sure to use the extensions_custom.conf file.  In a "vanilla" system (like Asterisk or TrixBox) the "normal" place to put custom changes would be extensions.conf or extensions_additional.conf.  Both of these files are maintained through and by FreePBX - changes to them will be overwritten.

An example of an SCCP specific element is the "Under Chin" paging macro for SCCP phones.

<pre>; Underchin paging for SCCP Phones
[macro-underchin-paging-sccp]
exten => s,1(check),ChanIsAvail(SCCP/${ARG1},sj)
exten => s,n,Dial(SCCP/${ARG1}/aa=2wb,5,A(tt-weasels))
exten => s,GoTo(102)
exten => s,check+101,Busy(20)
exten => s,n,Macro(hangupcall,)
</pre>

The things that make this SCCP specific are the ChanIsAvail function and the Dial function.  Everything else is straight dialplan syntax. 

One other important note - if you need to change items that FreePBX automatically includes (e.g., the 's' extension in an "immediate" phone) you may need to modify the extensions_freepbx_override.conf file instead.

Management
==========
There is now a management page for SCCP phones. Check the FreePBX "contrib" directory. It is still "in Alpha" and may not be complete. but there is a page. The software updates both the configuration files and the real-time database.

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

The following options all pertain to the operation of the specific line, regardless of the device they will be used on.  This last piece, called "sccp_lines.conf" (in our three piece example) includes the operational line definition of the channel SCCP/510. Note that this file contains the defintions for the extensions in the."SCCP Setup" section above. 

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
[79xx](!)             ; this is a template defintion for the 79xx series phone.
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

Tips and Tricks
===============

Realtime Options
----------------
To quickly change speeddials or other display elements on your SCCP connected phone, make your changes to the real-time database defined in sccp.conf.  Update the tables identified in the sccp.conf file directives "devicetable=" and "linetable=". Note that once you set up the real-time database, you should not use the same definitions for devices and lines in the sccp.conf. Unpredictable results are likely if you have different options specified in both locations.

Be sure to update the appropriate res_\*mysql.conf file to connect the realtime engine to the changes in the extconfig.conf file.

    echo "sccpdevice => mysql,asterisk,sccpdevice" \>\> /etc/asterisk/extconfig.conf
    echo "sccpline => mysql,asterisk,sccpline" \>\> /etc/asterisk/extconfig.conf
    mysql -p asterisk < /usr/src/chan-sccp-b/conf/mysql-v5.sql

This information may need to change with FreePBX 13.

One-way audio after coming off hold
-----------------------------------
From time to time, people will experience a problem with one-way or no audio after coming back from "on-hold" or "in-queue".  This problem can be traced to the fact that most sound files for Music On Hold and Announcements are stored as GSM files, but SCCP doesn't support GSM codecs natively.  The solution to the problem is to transcode your sound files into the format(s) you use.  For people in the US, the default should be "U-Law" and for everyone else, the default is "A-Law".
<pre>
#!/bin/sh
#
# Convert Music On Hold to native codecs.
#
for y in ulaw alaw
do 
    for x in /var/lib/asterisk/moh/*.gsm; 
    do 
        asterisk -rx "file convert $x /var/lib/asterisk/moh/`basename $x .gsm`.$y"; 
    done
done
</pre>
Note that production systems should always statically transcode their files (when possible) to minimize transcoding on the fly.

FreePBX Specifics
=================
There are some FreePBX "unique" elements that you need to be aware of.

1) When using FreePBX, double check the context in which your phones will be installed. The normal context for chan-sccp-b is "default", which is equivalent to "from-internal" in FreePBX. Some users find that "from-internal-xfer" works better for them than the stock "from-internal". The "bad-numbers" context was not entailed in "from-internal-xfer", speeding up dialing in countries not having a fix number dialplan (germany for example).

2) When configuring your system, if you have problems with RTP working sporadically when you allow the system to bind to 0.0.0.0, change the bind address to the server address of your PBX. If your server lives behind a NAT, your server address will probably be something like 192.168.x.x or 10.0.0.x. If not, if the system has multiple NICs and only one is associated with PBX functionality, or if the system is dual-addressed, use the address of the interface that the SCCP phones connect to. For most installations, 0.0.0.0 should work fine - you should only do this is you are having one-way audio problems with JUST your SCCP phones.

FreePBX Related Links / Snippets
-----------------
* [[Setup FreePBX]]
* [[Intercom HOW-TO]]
* [[Update Compiler - Devtools on CentOS]]
* [Realtime DB](Realtime DB-FreePBX)
