What can chan-sccp-b do, what other skinny channel drivers cannot, for example:

Feature                              | Description
------------------------------------ | -----------------
[[Shared Lines]]                     | Chan-sccp supports Shared Line or better Shared Extension Appearance (SEA)
[[Dynamic Speeddials]]               | Hinted Dynamic Speeddials which also displays Remote Call Information
[Custom SoftkeySets](Softkeys)       | You are free to arrange the displayed softkeys per devicestate using a [SoftkeySet](Softkeys)
[[Dialplan Functions]]               | We supply an extensive set of [[Dialplan Functions]] which allow you to retrieve device, line and channel information and control SCCP Devices from the dialplan.
[Device State](DeviceState)          | Custom and [DeviceState] is supported
[[Realtime Configuration]]           | Use realtime / database to provide device / line and button configuration
[Feature Button](Button-Configuration) | You can add multiple Feature Buttons via the device [[Button Configuration]]
[Enbloc Dialing](Digit-timeout---Enbloc Dialing) | We support standard enbloc dialing to speed up number resolving on (java) devices, which is the default dialing mode on these phones.
[Simulated Enbloc Dialing](Digit-timeout---Enbloc Dialing) | We support so called simulated enbloc dialing to speed up number resolving on (pre java) devices
[Hotline Functionality](Hotline)     | Provision a device without an entry in the sccp.conf / realtime db
[Private line automatic ringdown](AdHoc---Plar) | Adhoc dialing an extension by going offhook
[[SubscriptionId]]                   | Overwrite/Extend the caller id / name on a Sharedline member basis
[[Module Reload]]                    | Will only restart the devices that have major changes (requiring a restart)
[BLF](Busy Lamp Field)               | Busy Lamp Field support advanced presence information via Hints
[[DirectRTP]]                        | Both Direct and Indirect RTP/Media are supported
[[DTMF]]                             | Inband DTMF, Out-of-Band (RFC2833), and Cisco Skinny mode are supported
[IPv4 and IPv6](IPv6-Configuration)  | We support both IPv4 and IPv6
[[NAT]]                              | Nat is supported out of the box without the need for ICE or STUN
[CallGroup / PickupGroup](Pickup-and-Gpickup) | Pickup and Pickup Group are supported (including Named Callgroup's and Named PickupGroup's)
[[Transfer]]                         | Both Directed Transfer and blind Transfer are supported via SoftKeys
[[CallListStateUpdate]]              | Show Asterisk HintState in Missed Calls / Received Calls / Placed Calls Menu's
[[Call Quality Statistics]]          | After each call the audio quality statistics are gathered and processed
[[CLI Functions]]                    | Extensive list of CLI Functions to manage the module/devices/lines/channels
[[AMI Functions]]                    | Extensive list of AMI Functions to control the module/devices/lines/channels
[[Visual-Parking-Lot]]               | Feature button with attached Visual Representation for all the parked calls
[[Active-Phonebook-Status-Feedback]] | Get active feedback from the phonebook about remote extensions

Which Feature was introduced in what version
------------------
New Since:
* [[New in V3]]
* [[New in V4.1]]
* [[New in V4.2]]