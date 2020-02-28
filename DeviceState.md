## Abstract

Chan-SCCP allows you to set buttons interacting with Device States. These buttons are known to perform two roles at the same time:
* **Monitor:** It shows the custom device state from asterisk (Off when the state is NOT_INUSE, lit orange when the state is INUSE);
* **Control:** It toggles the device state between NOT_INUSE and INUSE when the user presses the button.
This is pretty useful when, if you want to give the ability to some users to control something (in your dialplan or elsewhere) besides monitoring something (a queue, a device, etc).

As you probably already noticed, JAVA-based phones like 79x1, 79x2, 79x5 and 7970, have the ability to light up the buttons with different colors, make them blink with different rythms, and show an icon in front of it. 

### Custom Device State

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

### Reporting State of a Extension in Asterisk Dialplan

This will make chan-sccp report back the device_state back to asterisk, to be used by for example the Dialplan DEVICE_STATE function as such:

    exten => s,1,NoOp(My phone state is currently ${DEVICE_STATE(SCCP/98011)})

Note: This feature is enabled by default. To disable it, please use the _--disable-devstate-feature_ configure flag.

### Example Use of Custom Device State:

To show the current state of a Custom device state, you just use the name of the Custom devstate variable, like so:

    exten => s,1,NoOp(My coffee machine state is currently ${DEVICE_STATE(Custom:coffee)})

See Also: [[Monitor and Pickup Incoming Calls via Speeddial Using Custom Devstate]] shows an example of using the Custom Devstate.

## Customizing feature colors/rythm and icons

You can extend the use of devstate blf feature buttons by defining your own states/cycles/color/rythm and icons.

    button = feature, [Label], devstate, [devstate-name], [specification]

Examples:

    button = feature, myCustom1, devstate, custom1, 00001|10012|22321
    button = feature, myCustom2, devstate, custom2, 00001|10012|22323|33331
    button = feature, cycle, devstate, cycleAll, 00001|10012|22323|33334|44325|55116|66227|77118|81230

Label: TextLabel on the button
devstate-name: Named used to defined the `Custom:xxxx` in asterisk
specification: series of states to monitor and cycle through, explained below

The series of numbers at the end of the line is devided in in groups of 5 numbers separated by a '|'. These number follow the following schema:

No | Type      | Explanation                                        | Possible Values
-- | --------- | -------------------------------------------------- | ---------------
1  | CurState  | Device State to repond to                          | 1:NOT_INUSE, 2:INUSE, 3:BUSY, 4:INVALID, 5:UNAVAILABLE, 6:RINGING, 7:RINGINUSE, 8:ONHOLD
2  | RythmCode | Rythm of the ButtonLight                           | 0:off, 1:on, 2-7:different_speeds
3  | ColorCode | Color of the ButtonLight                           | 0:off, 1:green, 2:red, 3:orange
4  | IconCode  | Icon to show next to the textLabel                 | 0:off, 1:open, 2:closed, 3:box
5  | NextState | Next state to switch to when the button is pressed | 1:NOT_INUSE, 2:INUSE, 3:BUSY, 4:INVALID, 5:UNAVAILABLE, 6:RINGING, 7:RINGINUSE, 8:ONHOLD

The first entry in the series is the initial state to switch to when the device registers and the Custom:devstate is not defined in asterisk yet.

#### RythmCodes

RythmCodes:

Code | Description  | Phone Image | Addon Image
---- | ------------ | ----------- | ------------
0    | off          | ![devstate_phone_off](images/devstate_phone_off.gif) | ![devstate_addon_off](images/devstate_addon_off.gif)
1    | off          | ![devstate_phone_off](images/devstate_phone_off.gif) | ![devstate_addon_off](images/devstate_addon_off.gif)
2    | permanent on | ![devstate_phone_on](images/devstate_phone_on.gif) | ![devstate_addon_on](images/devstate_addon_on.gif)
3    | rapid blink  | ![devstate_phone_rapid](images/devstate_phone_rapid.gif) | ![devstate_addon_rapid](images/devstate_addon_rapid.gif)
4    | fast blink   | ![devstate_phone_fast](images/devstate_phone_fast.gif) | ![devstate_addon_fast](images/devstate_addon_fast.gif)
5    | slow blink | ![devstate_phone_slow](images/devstate_phone_slow.gif) | ![devstate_addon_slow](images/devstate_addon_slow.gif)
6    | slow blink | ![devstate_phone_slow](images/devstate_phone_slow.gif) | ![devstate_addon_slow](images/devstate_addon_slow.gif)
7    | rapid blink  | ![devstate_phone_rapid](images/devstate_phone_rapid.gif) | ![devstate_addon_rapid](images/devstate_addon_rapid.gif)

RythmCodes:
0. off
1. off
2. permanent on
3. rapid blink
4. fast blink
5. normal blink
6. normal blink
7. rapid blink

![devstate_multiblink](images/devstate_multiblink.gif)

### Clarification

    button = feature, myCustom1, devstate, custom1, 00001|10012|22321

New button entry of type devstate feature button, using 'MyCustom1' as the Text Label. It will connect to the asterisk 'Custom:custom1' devicestate. When this devicestate is not yet present in asterisk it will use the '00001' initializer, causing it to switch to state 1 which is NOT_INUSE.

Because the state has just changed to NOT_INUSE, asterisk will tell use the current state is 1:NOT_INUSE. This '1' value is looked up and matched the '10012' entry, where the first '1' matches the state. The light will be turned off (no color (0), no rythm (0), and will show an open option icon (1). When the button is now pressed, the state will switch to '2' : IN_USE.

_Note: how this myCustom1 devstate feature button resembles the standard devstate feature button (where no specification is given)._