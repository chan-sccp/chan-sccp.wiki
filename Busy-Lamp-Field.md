Also see [Button Configuration](Button-Configuration) for the general configuration of a button including BLF speeddial.

## Advanced Examples:
### Monitoring a Queue using a BLF Speeddial and Pickup from the queue on press 

So we need to create a queue using (queues.conf):
```
[it_queue]
musicclass = default
announce = queue-markq
strategy = rrmemory
announce-frequency = 90
min-announce-frequency = 15
timeout = 5
retry = 3
timeoutpriority = app|conf
periodic-announce = queue-periodic-announce,your-call-is-important,please-wait
member => SCCP/111
member => SCCP/112
member => SCCP/113
```

Add the queue handling to the dialplan (extensions.conf):
```
[it-queue]                                             ; queue context, not available to the outside
exten => it,1,Set(_PICKUPMARK=itqueue)                 ; setup a pickupmark to be able to pickup this call later
exten => it,n,Queue(it_queue,crhH,,,127)               ; direct call to the queue

[trusted_section]                                      ; incoming calls are routed here
exten => 8501,hint,Queue:it_queue                      ; Provide a hint for the queue

exten => 8501,1,Goto(it-queue,it,1)                    ; Ring the queue

exten => _**8501,1,Pickup(itqueue@PICKUPMARK)          ; Pickup from itqueue using pickupmark
```

And add a new BLF speeddial to our phone (sccp.conf)
```
[SEPXXXXX]
button = speeddial, ITQueue, **8501, 8501@trusted
```
Calls come in through trusted context, hint is set for the queue (apparently that was added in asterisk-1.8). Call is routed to the it-queue context using goto. For the queue is entered we set a pickupmark, to make it easier to the call up. A speeddial is added to the phone, which monitors the hint for the queue. When pressing the speeddial it calls **8501, which forces the pickup using the pickupmark set before.

You can further extend this by adding Queue Sign-in/Sign-out, see:
[[Sign In/Out of Queue using BLF. Monitor Queue using BLF, allow pickup]]