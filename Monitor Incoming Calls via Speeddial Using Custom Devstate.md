Monitor Inbound Calls via Speed-dial Using Custom Dev-state 
============================================================

You could specify the following hinted speeddial button in sccp.conf:

    [SEP.......]
    button = speeddial, CarDealership, **001123456789123, 001123456789123@inbound-hint

Notice that we are calling a specialized number when the speeddial is pressed so that we can handle this speeddial press in a specific manner.

If extensions.conf you would then need to create a custom device state entry with an associated hint in the inbound-hint context, like so:

    [inbound-hint]
    exten => _XXX.,hint,custom:inbound_${EXTEN}

In the context where incoming calls are processed you should switch the custom device state to ringing before dialing the destination extension. During the actual DIAL() we fire off a macro to switch this custom device state to INUSE, like so:

    [handle_incomingcall_context]
    exten => _X.,1,Noop(Handle Incoming Call)
    exten => _X.,n,Set(_PICKUPMARK=${CALLERID(num)})
    exten => _X.,n,Set(DEVICE_STATE(Custom:inbound_${CALLERID(num)})=RINGING)
    exten => _X.,n,Dial(SCCP/${EXTEN},30,wtM(set_inboundhint^${CALLERID(num)}))
    ...

When handling the hangup event for this call we need to make sure to set the custom device state back to NOT_INUSE.

    [handle_incomingcall_context]
    ...
    exten => h,1,noop(hangup)
    exten => h,n,Set(DEVICE_STATE(Custom:inbound_${CALLERID(num)})=NOT_INUSE)
    ...

In the DIAL command above we called a macro called: "set_inboundhint", which should also be defined of course:

    [macro-set_inboundhint]
    exten => s,1,noop(reset hint for inbound call ${ARG1})
    exten => s,n,Set(DEVICE_STATE(Custom:inbound_${ARG1})=INUSE)

Now we should have a flashing speeddial on the sccp phone when we have an incoming call from 001123456789123. To answer this call when the speeddial is pressed we will have to intercept the speeddial button press.

    [handle_outboundcall_context]
    exten => _**001.,1,Noop(Handle outgoing speeddial call to ${EXTEN:2})
    exten => _**001.,n,ExecIf($[ ${DEVICE_STATE(Custom:inbound_${EXTEN:2})} = RINGING ]?Pickup)
    ...
    exten => _**001.,n,Dial(${EXTEN:2},30,tT)
    exten => _**001.,n,Hangup()
    ...
    exten => _**001.,n(Pickup),Noop(Pickup Ringing Incoming Channel Instead)
    exten => _**001.,n,Set(DEVICE_STATE(Custom:inbound_${EXTEN:2})=INUSE)
    exten => _**001.,n,Pickup(${EXTEN:2}@PICKUPMARK)
    exten => _**001.,n,Hangup()

(Example created by Marcello)