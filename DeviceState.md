You have the option to use configure directive –enable-devstate-feature. This will make chan-sccp report back the device_state back to asterisk, to be used by for example the Dialplan DEVICE_STATE function as such:

    exten => s,1,NoOp(My phone state is currently ${DEVICE_STATE(SCCP/98011)})

Custom Device State
-------------------
If you add a new devstate button to you sccp.conf like so, you will have a new custom device state which can be set and monitored using:
    button = feature, Coffee is Ready, devstate, coffee
(See [Button Configuration] for more).

When you press this button the device state will go from NOT_INUSE to INUSE and back again

You can then switch the feature devstate button on and of from the dialplan with

    exten => s,1,Set(DEVICE_STATE(Custom:coffee)=INUSE)

To signal everyone that the coffee is ready.

From the console(CLI) this can be handled via:

    devstate change Custom:coffee INUSE

The new phones models with lighted buttons will nicely light up their buttons upon "INUSE".

Example Use of Custom Device State:
------------
[[Monitor and Pickup Incoming Calls via Speeddial Using Custom Devstate]] shows an example of using the Custom Devstate.
[[Sign In/Out of Queue using BLF. Monitor Queue using BLF, allow pickup]] also uses DEVICE_STATE updaes