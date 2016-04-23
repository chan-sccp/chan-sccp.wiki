New in V3
=========

Shared Lines
------------
Shared lines is simple, and is activated readily by registering multiple phones on the same line. That's all, no extra options required. What happens is that all phones on a shared line "see" the calls of the other phones and vice versa. If you have a call on a shared line, just press "hold" on one phone and resume that call with "resume" on another phone.

Earlier, without shared lines, registering multiple phones on the same line lead to an error that the line was already in use. Now, you simply get a shared line.

Phone Buttons
-------------
We do not use the different autologin, speeddial options any longer, instead V3.1 uses a unified scheme for adding buttons: Each button is added to the phone in the order as specified in the config file by specifying a "button" assignment. Goto [Button Configuration] to find out more.

Dynamic SpeedDials
------------------
[Dynamic SpeedDials] give additional information about the status of the lines assigned the speeddial. The Icon displayed changes to indicate "IDLE", "DND", "IN USE" and "RINGING". In the latest version this feature is

New hotline feature
-------------------
Setting the [Hotline] Feature on a device, will make it connect to a predefined extension as soon as the Receiver is picked up or the "New Call" Button is pressed. No number has to be given. This works even on devices which have no entry in the config file or realtime database.

Adhoc Dialing / Plar Feature
----------------------------------
Adhoc Number or Private-line automatic ringdown (PLAR): Adhoc/PLAR circuits have statically configured endpoints and do not require the user dialing to connect calls.

Look at [AdHoc - Plar] for more information.

Softkey Configuration
---------------------
Starting with V3, [Softkeys] can be arranged in any order your want them to show up. You can create multiple Softkeysets which can be assigned to one or more devices.

Reload Howto
------------
When chan-sccp-b has been configured with the –with-dynamic-config during the build fase. The new "sccp reload" function will be availble in from the CLI inside asterisk. When run, chan_sccp-b will reload the sccp.conf file and update all it's structures. When necessary phones will be sent a reset to make them reload their configuration. When a phone is currently in used, but would need to be reset, it will reset as soon as the current call is hungup.

Dialplan functions
-----------------------------
We have added/extended/changed the dialplan functions in V3.1. Please checkout [Dialplan Functions] to find out how to use them and or update your setup.

DeviceState Handling
--------------------
Since V3.1 we are able to Set [DeviceState] and toggle custom devices using feature buttons (see[Button Configuration]).