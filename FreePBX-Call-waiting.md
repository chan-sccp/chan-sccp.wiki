### Tired of listening to just beeps when he talks ?

This piece of code found on the Internet. <br>
This small addition will make your work more interesting.
It will be useful to alert the caller in case the called party is talking.
In this case, the calling party will hear the information that the line is busy, and the called device will display information that it is being called.
In the latest versions of freepbx you just need to add the following lines to the extensions_custom.conf
 file.

````
[macro-dialout-one-predial-hook]
exten => s,1,Noop(-------------------HINT STATUS - ${EXTENSION_STATE(${DEXTEN})} ---- ${D_OPTIONS})
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "INUSE"]?Playback(beep&vm-isonphone&pls-try-call-later))
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "INUSE"]?Set(D_OPTIONS=Ttm))
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "RINGINUSE"]?Playback(beep&vm-isonphone&pls-try-call-later))
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "RINGINUSE"]?Set(D_OPTIONS=Ttm))
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "UNAVAILABLE"]?Playback(vm-extension&vm-isunavail&pls-try-call-later))
exten => s,n,ExecIf($["${EXTENSION_STATE(${DEXTEN})}" = "UNAVAILABLE"]?Hangup())
````

In this example you uses voice templates from VoiceMail vm-isonphone, etc.
You can also put your persanal voice answers in /var/lib/asterisk/sounds

It is important to remember for the extension to set the :
* Call Waiting = ENABLE <br>
Otherwise, the subscriber will hear only busytones.