Button Configuration
====================
We do not use the different autologin, speeddial options any longer, instead chan-sccp-b uses a unified scheme for adding buttons: Each button is added to the phone in the order as specified in the config file by specifying a "button" assignment. The syntax is:

    button = <empty|line|speeddial|feature|service>[, name[, option1[, option2]]]

buttons come in the following flavours:

* empty: Empty button (no options)
* line: Registers the line with identifier specified as \[name\]
* speeddial: Adds a speeddial with label \[name\] and \[option1\] as number Optionally, \[option2\] can be used to specify a hint by extension@context as usual.
* service: Adds a service url
* feature button: Specialized Feature Buttons

Feature Buttons have an on/off status represented on the device with a tick-box and can be used to set the device in a particular state. Currently Possible \[option1\],\[option2\] combinations:

* privacy,callpresent = Make a private call, number is suppressed
* privacy,hint = Make a private call, hint is suppressed
* cfwdall,number = Forward all calls
* cfwbusy,number = Forward on busy
* cfwnoaswer,number = Forward on no-answer (not implemented yet)
* DND,busy = Do-not-disturb, return Busy signal to Caller
* DND,silent = Do-not-disturb, return nothing to caller
* monitor = Record Calls using AutoMon (asterisk 1.6.x only)
* devstate,custom_devstate = Device State Feature Button (since asterisk 1.6.1). custom_devstate is the name of the custom devicestate to be toggled, See [DeviceState] for more information.
* hold = To be implemented
* transfer = To be implemented
* multiblink = To be implemented
* mobility = To be implemented
* parkedcalls = To be implemented
* conference = To be implemented

In a configuration file this would/could look like:

<pre>
button = line, 519
button = line, 520@01: Phone1
button = line, 521@02: Phone1!silent
button = line, 522@03: Phone1, default
button = empty
button = speeddial, "Cantine", 332, 332@hints
button = service, "Asterisk", "www.asterisk.org"
button = feature, "privacy callpresent", privacy, callpresent
button = feature, "callforward busy", cfwdbusy, 529
button = feature, "DND busy", "DND", "busy"
button = feature, "Record Calls", monitor
</pre>

Go to [setup hints], to find out more about hints and how they are used.
Also visit [Shared Lines] and [SubscriptionId] to find out the more advanced options for line configuration.