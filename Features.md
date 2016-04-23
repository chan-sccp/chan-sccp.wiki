Features
========

What can chan-sccp-b do, what other skinny channel drivers cannot, for example:

* [Asterisk](http://www.asterisk.org/)-1.6 - [Asterisk](http://www.asterisk.org/)-13 are supported using the same code base
* Share a line between multiple devices [Shared Lines](Shared Lines)
* Hinted [Dynamic Speeddials](Dynamic Speeddials) displaying remote call information.
* Custom [SoftkeySets](Softkeys)
* Read/Change Device/Line/Channel settings from the Dialplan using [Dialplan Functions](Dialplan Functions)
* Set [Device State](DeviceState) using a [Feature Button](Button Configuration)
* Support for Distributed Device State, aka [devstate]
* Simulated Enbloc Dialing for Older devices, checkout: [Digit timeout - Enbloc Dialing](Digit timeout - Enbloc Dialing)
* [Hotline Functionality](Hotline) to a device
* Adhoc Dialing of a number when picking up the receiver, a.k.a. [Private line automatic ringdown](AdHoc - Plar)
* [Redial Menu](Redial Menu) instead of single number redial
* [Different CallerID's per Shared Line](SubscriptionId)
* [Realtime Configuration](Realtime Configuration)
* Fully integrated [Conferencing](Conferencing) Solution with [Cisco-XML](Cisco-XML) Conference Management under the [ConfList](ConfList) Softkey
* Dynamic [Module Reload](Module Reload) which will only restart the devices for which there are changes.
* Advanced Speeddial with [BLF](Busy Lamp Field)/[busy lamp field](Busy Lamp Field) support (with [Advanced Presence](Busy Lamp Field))
* [Video Calls](Video Calls)
* Direct Media [DirectRTP](DirectRTP) / In-direct Media [IndirectRTP](DirectRTP)
* Inband [DTMF](DTMF) / OutOfBand [DTMF](DTMF) (RCF2833)
* [IPv4 and IPv6](IPv6 Configuration)
* [CallGroup / PickupGroup](Pickup and Gpickup) / [Named CallGroup / Named PickupGroup](Pickup and Gpickup)
* Show Asterisk HintState in Missed Calls / Received Calls / Placed Calls Menu's, aka [CallListStateUpdate](CallListStateUpdate)
* Extensive [CLI Functions](CLI Functions) to manage the module/devices/lines/channels
* Extensive [AMI Functions](AMI Functions) to control the module/devices/lines/channels
