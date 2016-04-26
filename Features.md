Features
========

What can chan-sccp-b do, what other skinny channel drivers cannot, for example:

* [Asterisk](http://www.asterisk.org/)-1.6 - [Asterisk](http://www.asterisk.org/)-13 are supported using the same code base
* Share a line between multiple devices [[Shared Lines]]
* Hinted [[Dynamic Speeddials]] displaying remote call information.
* Custom [SoftkeySets](Softkeys)
* Read/Change Device/Line/Channel settings from the Dialplan using [[Dialplan Functions]]
* Set [Device State](DeviceState) using a [Feature Button](Button Configuration)
* Support for [[Distributed Device State]], aka [devstate](Distributed Device State)
* [Simulated Enbloc Dialing](Digit timeout - Enbloc Dialing) for Older devices
* [Hotline Functionality](Hotline) to a device
* Adhoc Dialing of a number when picking up the receiver, a.k.a. [Private line automatic ringdown](AdHoc - Plar)
* [[Redial Menu]] instead of single number redial
* [Different CallerID's per Shared Line](SubscriptionId)
* [[Realtime Configuration]]
* Fully integrated [[Conferencing]] Solution using [[Cisco-XML]] for Conference Management under the [[ConfList]] Softkey
* Dynamic [[Module Reload](] which will only restart the devices that have major changes (requiring a restart).
* Advanced Speeddial with [BLF](Busy Lamp Field)/[[Busy Lamp Field]] support (with [Advanced Presence](Busy Lamp Field))
* [[Video Calls]]
* Direct Media [[DirectRTP]] / In-direct Media [IndirectRTP](DirectRTP)
* Inband [[DTMF]] / [OutOfBand DTMF](DTMF) (RCF2833)
* [IPv4 and IPv6](IPv6 Configuration)
* [CallGroup / PickupGroup](Pickup and Gpickup) / [Named CallGroup / Named PickupGroup](Pickup and Gpickup)
* Show Asterisk HintState in Missed Calls / Received Calls / Placed Calls Menu's, aka [[CallListStateUpdate]]
* Extensive [[CLI Functions]] to manage the module/devices/lines/channels
* Extensive [[AMI Functions]] to control the module/devices/lines/channels
