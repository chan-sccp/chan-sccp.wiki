To function, IP phones must register with a CallManager (Asterisk + chan-sccp in our case). The phones first determine a prioritized list of CallManager nodes with which to register (from cnf.xml). After a list of CallManager nodes is determined, the phone attempts to register with the first (primary) CallManager node. If registration succeeds, the primary CallManager node is responsible for handling the exchange of SCCP messages necessary for call control for the IP phone. The IP phone also establishes and maintains a connection to a secondary CallManager node, with which it registers in the event that the phone loses connectivity with the primary CallManager node.

Keepalive
---------
The phone sends a KeepAlive message to the server with which it is currently registered. The interval between KeepAlive messages to the primary and secondary CallManager nodes is configurable via the Station KeepAlive Interval and Station and Backup Server KeepAlive Interval service parameters respectively (Service > Service Parameters > select a server > Cisco CallManager); the default interval is 30 seconds for the primary node and 60 seconds for the backup node. The phone detects connection problems with CallManager through KeepAlive or TCP/IP errors on call signaling traffic. If the phone cannot reestablish the connection to the primary CallManager node, the phone registers to the secondary CallManager (failover) and continues operation. The phone attempts to reconnect to the primary CallManager and if successful, the phone unregisters from the secondary CallManager and re-registers with the primary CallManager (fallback). This process is known as failover and fallback.

* [Read more about Keepalive Timeing](Keepalive-and-Failover-Architecture)
* [Read more asterisk research into keepalive and skinny](https://wiki.asterisk.org/wiki/display/AST/Keepalives)

SRST
----
You can also configure a Survivable Remote Site Telephony (SRST) reference as the last device in the CallManager(CM) list. This proves especially useful in a remote site configuration where the phones and Asterisk are connected over a WAN network. SRST provides users with fallback support for the IP phones that cannot access the primary, secondary, or tertiary Asterisk Node in the CallManager List because of an Asterisk Node failure or loss of connectivity across the WAN. For the remote sites attached to multiple-service routers across the WAN, SRST ensures that your remote users receive continuous (although minimal) service by providing call handling support directly from the SRST router.

When IP phones lose contact with primary, secondary, and tertiary Asterisk Nodes (CM's), they must establish a connection to a local SRST router to sustain the call-processing capability necessary to place and receive calls. The IP phone retains the IP address of the local SRST router as a default router in the Network Configuration area of the Settings menu. The Settings menu supports a maximum of five default router entries; however, the cnf.xml accommodates a maximum of three entries. When a secondary Asterisk Node is not available on the network, the local SRST Router's IP address is retained as the standby connection for Asterisk Node during normal operation.

Typically, it takes three times the [keepalive](registration,-keepalive-and-srst#keepalive) period for a phone to discover that its connection to CM has failed. The default keepalive period is 30 seconds. If the phone has an active standby connection established with a SRST router, the fallback process takes 10 to 20 seconds after connection with CM is lost. An active standby connection to a SRST router exists only if the phone has the location of a single CM in its Manager list. Otherwise, the phone activates a standby connection to its secondary Asterisk Node.

If a IP phone has multiple CM's in its Manager list, it progresses through its list of secondary and tertiary Asterisk Nodes before attempting to connect with its local SRST router. Therefore, the time that passes before the IP phone eventually establishes a connection with the SRST router increases with each attempt to contact to a CM. Assuming that each attempt to connect to a CM takes about 1 minute, the IP phone in question could remain offline for 3 minutes or more following a WAN link failure.

> Adding the same fallback CM's multiple times will cause the device to loop between the two. This is not a good idea. If entering multiple CM entries in the Manager List, they should be different ones.

While in Cisco Unified CM fallback mode, Cisco Unified IP phones periodically attempt to re-establish a connection with CM at the central office. Generally, the default time that IP phones wait before attempting to re-establish a connection to a remote CM is 120 seconds. The keep alive time can be changed in sccp.conf. A manual reboot can immediately reconnect IP phones to CM. Or you can send 'sccp tokenack SEPxxxxx ' on the cli to call a device over to another server.

Using SRST requires that asterisk + chan-sccp is installed on that particular router. This can be done using newer openwrt installations for example. You could of course also route traffic through a linux pc and make it the default gateway for your phones, that would also make it a possible SRST candidate.

> You will either have to do some script to cache a local copy of the SRST adapted sccp.conf to your SRST router, or use a readonly database clone on the SRST router, which mirrors you central database in case the connection is lost. 

> Do not add the same SRST router multiple times, that will cause extra wait time, and does not serve any purpose.

Provisioning IP and TFTP
--------
The phone can use Domain Name Server (DNS) or Dynamic Host Configuration Protocol [DHCP](setup-dhcp-service) and 
Trivial File Transfer Protocol [TFTP](setup-tftp-service) to determine initially the IP address of the prioritized
list of CallManager nodes to which the phone can register. Although each of these services can ease implementation,
they are not all required.

DNS, for example, is not required if CallManager nodes use IP addresses as their names in the cnf.xml file; for networks not running DHCP, you can use static IP addressing. The figure below shows the interaction of the phone with DNS, DHCP, TFTP, and CallManager during the initial registration.

![Cisco IP Phone Initialization](images/cisco-ip-phone-initialization.png)
