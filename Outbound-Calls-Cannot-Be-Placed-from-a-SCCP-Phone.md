If a call cannot be placed from a SCCP phone, perform the following tasks as necessary:

* Verify that the SCCP phone network configuration IP address parameters have been correctly entered or received from a DHCP server.
* Verify that the Asterisk server used by the phone is working properly.
* Verify that the chan-sccp-b module has been loaded correct and does respond to commands like 'sccp show version'
* Verify that the context used by the sccp line does exist and contains either the destination tried or includes the context that contains the destination. You can try adding a simple test extension to the context used to see if that is reachable.
* When trying to reach a device using a different channel type (like SIP/IAX for example), make sure this channel driver is loaded and the device reachable / connected. If not follow their troubleshooting guidelines.
* Set 'sccp debug core, pbx' and review the logging produced.