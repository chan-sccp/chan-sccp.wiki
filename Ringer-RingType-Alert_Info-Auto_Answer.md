The following Ringtypes are available in chan-sccp:
* inside
* outside
* feature
* silent
* urgent

### Setting the RingType in sccp.conf for all devices:
```
[general]
ringtype=inside
```

BTW: Current default is "outside"

### Using the 'ringer' Dial Parameter
Definition: ```Dial(SCCP/[Extension]/ringer=[ringertype], [timeout], [flags]);```

For example: ```Dial(SCCP/1100/ringer=urgent, 60);```

### Using ALERT_INFO setting
Example:
```
Set(__ALERT_INFO="urgent");
Dial(SCCP/1100, 60);
```

Besides the ringtypes noted above, you can also use asterisk's bellcore versions (which can also be used for other channel types like sip). For example:
```
Set(__ALERT_INFO="bellcore-dr5");
Dial(SCCP/1100, 60);
```

We have mapped these bellcore values as follows.
* bellcore-dr1 = inside
* bellcore-dr2 = outside
* bellcore-dr3 = feature
* bellcore-dr4 = not mapped
* bellcore-dr5 = urgent

### Overwrite ringtype using a button definition
Example: ```button = line, 1100!silent```

This will create a button that is silent by default (will not ring), the incoming call is still indicated on the phone though. You can overwrite the button silent parameter by giving the incoming call ringtype='urgent'. If the incoming call is urgent, silence will be broken and the line will ring.

### Using AUTO_ANSWER setting

You can use this to automatically answer an incoming call. Using 1way(1w) will switch mute the microphone on the incoming side, after answering the call.

Definition: ```Dial(SCCP/[Extension]/aa=[1w|w2], [timeout], [flags]);```

Example:
```
Set(__AUTO_ANSWER=2way);
Dial(SCCP/1100, 60);
```
or
```
Dial(SCCP/1100/aa=1w, 60);
```

