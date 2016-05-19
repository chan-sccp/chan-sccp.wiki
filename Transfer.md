There are two methods of using transfer, depending on the sccp.conf parameter
transfer_on_hangup. This parameter can be set in the [general] or per [device]

**sccp:conf transfer_on_hangup=no (this is the default)**

This is the normal/default behaviour of modern PBX's to handle transfer. It does however require pressing the transfer softkey twice, once to initialize transfer and once to complete.

***- Attended transfer:***

* We (the transferer) need to have an establish call with a remote party (we can be the called or the calling party)
* We need to press the TRANSFER softkey. In this moment the remote party (the transferee) will hear the music on hold.
* We need to enter the extension to which we want to transfer the transferee.
* Once the new called party answers the call, we have two options:
   1. If the called party accepts the receipt of the transferee, we press the TRANSFER softkey again, and then the communication will be established between the transferee and the called party. 
   2. If the called party declines the receipt of the transferee, we can simple hangup on the called party, and press resume on the call to the transferee, to tell them the bad news.

***- Blind transfer:***

* We (the transferer) need to have an establish call with a remote party (we can be the called or the calling party)
* We need to press the TRANSFER softkey. In this moment the remote party (the transferee) will hear the music on hold.
* We need to enter the extension to which we want to transfer the transferee.
* While the remote end is ringing, we can press the TRANSFER softkey again. From that moment the trasnferee will hear the ringout tone again and the called party phone continues to ring.

**sccp.conf:transfer_on_hangup=yes**

This resembles the way older/analog PBX's handle transfer more closely. It does reduce the amount of button-presses to deal with a transfer, it does have a small caveat, see below.

***- Attended transfer:***

* We (the transferer) need to have an establish call with a remote party (we can be the called or the calling party)
* We need to press the TRANSFER softkey. In this moment the remote party (the transferee) will hear the music on hold.
* We need to enter the extension to which we want to transfer the transferee.
* Once the new called party answers the call, we have two options:
   1. If the called party accepts the receipt of the transferee, we can simply hangup, and then the communication will be established between the transferee and the called party. 
   2. If the called party declines the receipt of the transferee, we can need to resume the call to the transferee or wait for the called party to hangup, so that we can resume talking to the transferee

Caveat: Cancelling a transfer when transfer_on_hangup is active, will require a little bit of instruction.

***- Blind transfer:***

* We (the transferer) need to have an establish call with a remote party (we can be the called or the calling party)
* We need to press the TRANSFER softkey. In this moment the remote party (the transferee) will hear the music on hold.
* We need to enter the extension to which we want to transfer the transferee.
* While the remote end is ringing, we can simple hangup. From that moment the trasnferee will hear the ringout tone again and the called party phone continues to ring.
