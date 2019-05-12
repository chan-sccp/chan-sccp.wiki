### Tired of listening to just beeps when calling someone who is already taking another call ?

This piece of code was found on the Internet.

A small addition will make your work more interesting. This is very useful for sccp devices because they usually allow you to receive multiple incoming calls at the same time.
This add-on will inform the caller if the called party is already talking.
In this case, the calling party will hear that the line is busy and the called device will display information that it is being called.
In the latest versions of FreePBX, you just need to add this to extensions_custom.conf file.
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

It is important to remember for the extension to have `Call Waiting = ENABLE`, Otherwise, the subscriber will hear only busytones.