In the sample below we:
- Create a new queue called it_queue, which deals with incoming call in a round robin fashion
- Direct incoming calls to this queue. The call is marked for pickup for later use.
- Add two BLF Speeddials to the phone which enable the user to:
  - Sign-in and out of the it_queue. When signed in the BLF speeddial will be INUSE and light up
  - Monitor the it_queue, to see if there are any active calls (even if currently signed out of the queue). They can press the speeddial to pickup the call even if it is not currently ringing on their device.
- We created a macro called queue-mgmt, which allows users to sign-in and sign-out of a queue, when they dial '*8501*', this extension is connected to the first BLF speeddial
- Picking up a call on a Queue extension is dealt with via '*8501*'
- The only context that needs to be included to reach the queues, would be 'queues'

queues.conf
```
[it_queue]
musicclass = default
announce = queue-markq
strategy = rrmemory
timeout = 5
retry = 3
timeoutpriority = app|conf
periodic-announce = queue-periodic-announce,your-call-is-important,please-wait
```

extensions.conf
```
[queues]
exten => 8501,hint,Queue:it_queue                                               ; Provide a hint for the queue
exten => 8501,1,Goto(it-queue,it,1)                                             ; Send a call to the the it-queue context

[trusted]
exten => _*8501*,1,Macro(queue-mgmt,it_queue)                                   ; Sign-in and Sign-out of Queue IT
exten => _**8501*,1,Pickup(it_queue@PICKUPMARK)                                 ; Pickup call from it_queue

[it-queue]
exten => qm_it_98011,hint,Custom:98011@it_queue                                 ; Potential queue members
exten => qm_it_98031,hint,Custom:98031@it_queue
exten => qm_it_98041,hint,Custom:98041@it_queue

exten => it,1,Set(_PICKUPMARK=it_queue)                                         ; Mark call for easy pickup
exten => it,n,Queue(it_queue,crhH,,,127)                                        ; Ring Queue
exten => it,n,Hangup()

[macro-queue-mgmt]                                                              ; Handle Queue Sign-in/Sign-out
exten = s,1,Noop(Sign-in/Sign-out of Queue for extension ${CALLERID(num)})      ; Debug Output
exten = s,n,NoCDR()                                                             ; Do not add this call to the CDR records
exten = s,n,Set(CID=${CALLERID(num)})                                           ; Save current CID
exten = s,n,Set(QUEUENAME=${ARG1})                                              ; Grab the name of the queue from the macro arguments 
exten = s,n,Set(PEERCHANNELNAME=SCCP/${SCCPLINE(current,name)})                 ; Save the current SCCP line name
exten = s,n,Set(QUEUEHINTNAME=${CID}@${QUEUENAME})                              ; Build Hint Name to update
exten = s,n,Set(QUEUEMEMBERS=${QUEUE_MEMBER_LIST(${QUEUENAME})})                ; Build list of current queue members
exten = s,n,Set(MEMBERCOUNTER=1)                                                ; Count Members
 
exten = s,n(begin),Set(CURRENTPEER=${CUT(QUEUEMEMBERS,\,,${MEMBERCOUNTER})})    ; Check if we are a member of this queue already
exten = s,n,GotoIf($["${CURRENTPEER}"=""]?add)                                  ; add member
exten = s,n,GotoIf($["${CURRENTPEER}"="${PEERCHANNELNAME}"]?remove)             ; remove member
exten = s,n,Set(MEMBERCOUNTER=${MATH(${MEMBERCOUNTER}+1)})                      ; update counter
exten = s,n,Goto(begin)                                                         ; loop
 
exten = s,n(add),AddQueueMember(${QUEUENAME},${PEERCHANNELNAME})
exten = s,n,Set(DEVICE_STATE(Custom:${QUEUEHINTNAME})=INUSE)
exten = s,n,Goto(end)
 
exten = s,n(remove),RemoveQueueMember(${QUEUENAME},${PEERCHANNELNAME})
exten = s,n,Set(DEVICE_STATE(Custom:${QUEUEHINTNAME})=NOT_INUSE)
exten = s,n,Goto(end)
 
;exten = s,n(end),Answer()
;exten = s,n,Wait(1)
;exten = s,n,Hangup()

exten = s,n(end),Hangup()
```

sccp.conf
```
[SEP002300110022]
...
button = speeddial, Register ITQueue, *8501*, qm_it_98041@it-queue
button = speeddial, Monitor ITQueue,  **8501*, 8501@queues
```
