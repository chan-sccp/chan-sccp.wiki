We do not use the different autologin, speeddial options any longer, instead chan-sccp-b uses a unified scheme for adding buttons: Each button is added to the phone in the order as specified in the config file by specifying a "button" assignment. The syntax is:

    button = <empty|line|speeddial|feature|service>[, name[, option1[, option2]]]

buttons come in the following flavours:

* empty: Empty button (no options)
* line: in three different flavors 
    * single line: Registers the line with identifier specified as \[name\]
    * shared line: Just register the same line on multiple devices
    * shared line + subscription id, to fix the order in which devices are connection to a shared line. With an option to extend or overwrite the cidnum / cidname combination when using this line to call out.
* speeddial: Adds a speeddial with label \[name\] and \[option1\] as number Optionally, \[option2\] can be used to specify a hint by extension@context as usual.
* service: Adds a service url
* feature button: Specialized Feature Buttons

Feature Buttons have an on/off status represented on the device with a tick-box and can be used to set the device in a particular state. Currently Possible \[option1\],\[option2\] combinations:

Currently available combinations: 
* privacy,callpresent = Make a private call, number is suppressed
* privacy,hint = Make a private call, hint is suppressed
* cfwdall,number = Forward all calls
* cfwbusy,number = Forward on busy
* cfwnoaswer,number = Forward on no-answer (not implemented yet)
* DND,busy = Do-not-disturb, return Busy signal to Caller
* DND,silent = Do-not-disturb, return nothing to caller
* DND = TriState Do-no-disturb, signalling state using BLF colors
* monitor = Record Calls using AutoMon (asterisk 1.6.x only)
* devstate,custom_devstate = Device State Feature Button (since asterisk 1.6.1). custom_devstate is the name of the custom devicestate to be toggled, See [[DeviceState]] for more information.
* devstate,custom_devstate,state_specificarion = Device State Feature Button. custom_devstate is the name of the custom devicestate to be toggled, See [DeviceState with state specification](DeviceState#customizing-feature-colorsrythm-and-icons) for more information. 
* parkinglot, parkinglot-name = shows all the currently occupied slots in the parkinglot

Future possibilities that could be added:
* hold = To be implemented
* transfer = To be implemented
* multiblink = To be implemented
* mobility = To be implemented
* conference = To be implemented

In a configuration file this would/could look like:

<pre>
button = line, 519                                   # single or shared line
button = line, 520@+01:cidname,label                 # shared line with fixed subscriptionid: 520, appending "01" to the cidnum and "cidname" to the cidname.
button = line, 521@+02:cidname,label!silent          # same as above, but does not ring audibly when called
button = line, 522@+03:cidname,buttonlabel!default   # same as above but use as the default line (overrulling line 519)
button = line, 523@=98041:myphone,ButtonLabel,01     # same as above but instead of appending the cidnum, it replaces the lines cidnum/cidname.
button = empty
button = speeddial, "Cantine", 332, 332@hints
button = service, "Asterisk", "www.asterisk.org"
button = feature, "privacy callpresent", privacy, callpresent
button = feature, "callforward busy", cfwdbusy, 529
button = feature, "DND busy", "DND", "busy"
button = feature, "Record Calls", monitor
button = feature, "parkslots", parkinglot, default
</pre>

Go to [[set-up-hints]], to find out more about hints and how they are used.
Also visit [[Shared Lines]] and [[SubscriptionId]] to find out the more advanced options for line configuration.