To function, IP phones must register with a CallManager (Asterisk + chan-sccp in our case). The phones first determine a prioritized list of CallManager nodes with which to register (from cnf.xml). After a list of CallManager nodes is determined, the phone attempts to register with the first (primary) CallManager node. If registration succeeds, the primary CallManager node is responsible for handling the exchange of SCCP messages necessary for call control for the IP phone. The IP phone also establishes and maintains a connection to a secondary CallManager node, with which it registers in the event that the phone loses connectivity with the primary CallManager node.

Keepalive
---------
The phone sends a KeepAlive message to the server with which it is currently registered. The interval between KeepAlive messages to the primary and secondary CallManager nodes is configurable via the Station KeepAlive Interval and Station and Backup Server KeepAlive Interval service parameters respectively (Service > Service Parameters > select a server > Cisco CallManager); the default interval is 30 seconds for the primary node and 60 seconds for the backup node. The phone detects connection problems with CallManager through KeepAlive or TCP/IP errors on call signaling traffic. If the phone cannot reestablish the connection to the primary CallManager node, the phone registers to the secondary CallManager (failover) and continues operation. The phone attempts to reconnect to the primary CallManager and if successful, the phone unregisters from the secondary CallManager and re-registers with the primary CallManager (fallback). This process is known as failover and fallback.

SRST
----
You can also configure a Cisco Survivable Remote Site Telephony (SRST) reference as the last device in the CallManager list. This proves especially useful in a remote site configuration where the phones and CallManager are connected over a WAN network. SRST provides users with fallback support for the IP phones that cannot access the primary, secondary, or tertiary CallManager in the CallManager because of CallManager failure or loss of connectivity across the WAN. For the remote sites attached to Cisco multiple-service routers across the WAN, SRST ensures that your remote users receive continuous (although minimal) service by providing call handling support directly from the SRST router.

Using SRST requires that asterisk + chan-sccp is installed on that particular router. This can be done using newer openwrt installations for example. You could of course also route traffic through a linux pc and make it the default gateway for your phones, that would also make it a possible SRST candidate.

Provisioning IP and TFTP
--------
The phone can use Domain Name Server (DNS) or Dynamic Host Configuration Protocol [DHCP](setup dhcp service) and Trivial File Transfer Protocol [TFTP](setup tftp service) to determine initially the IP address of the prioritized list of CallManager nodes to which the phone can register. Although each of these services can ease implementation, they are not all required.

DNS, for example, is not required if CallManager nodes use IP addresses as their names in the cnf.xml file; for networks not running DHCP, you can use static IP addressing. The figure below shows the interaction of the phone with DNS, DHCP, TFTP, and CallManager during the initial registration.

![Cisco IP Phone Initialization](images/cisco-ip-phone-initialization.png)
