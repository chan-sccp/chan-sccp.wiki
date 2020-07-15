What is chan-sccp-b
===================

Chan_SCCP is a replacement Channel Driver for chan_skinny in the Asterisk Channel Driver Library. It delivers better performance, scalability, interoperability and functionality than either chan_skinny or chan_sip on a SCCP/Skinny capable phone. It is still under heavy development but a stable release is also available for you to use.

To read more about asterisk, you can find a nice introduction here.

SCCP in relation to SIP/IAX/MGCP
--------------------------------

There are several methods to communicate with a VOIP Server. Next to the well known SIP Protocol there are Several others like: MGCP, IAX, IAX2, SS7 and SCCP. The SCCP protocol is sometimes refered to as SKINNY.

Several VOIP Phone Resellers have create phones that use the SCCP Protocol. The most well known at this moment is CISCO, but there are others like Kirk, Ixia, Symbol Techologies, SocketIP, Digium and Nokia.

IPBlue markets a software phone (soft phone) which uses SCCP for signaling and emulates a Cisco 7960 hardware phone.

SCCP as a Protocol
------------------

The Skinny Client Control Protocol (SCCP, or short Skinny) is a proprietary network terminal control protocol originally developed by Selsius Corporation. The term "Skinny" reflects that SCCP is a simple and uncomplicated ("lightweight") protocol requiring relatively little computer processing.

The SCCP technology is now owned and defined by Cisco Systems, Inc. as a messaging system between a Skinny client and the Cisco CallManager. Examples of skinny clients include the Cisco 7900 series of IP phones, Cisco IP Communicator softphone and the 802.11b wireless Cisco 7920.

Skinny is a lightweight protocol which allows for efficient communication with Asterisk. The SCCP Protocol is a lower level protocol when compared to for example SIP. In comparison to SIP, we can consider SCCP/Skinny Phones as dumb terminals. They normally need to be told everything they need to do. However just as with terminals gaining more state with later models, the same has happened with Skinny. Later models try to do more and more on their own, based on their current state.

The SCCP protocol is a statefull protocol, whereby both the server and the phone contain state, which should be kept in sync. There are no message to regain sync/state as far as we know, which makes this a little bit harder then necessary. Everything needs to be do done in lockstep.

It uses the Real-time Transport Protocol (RTP) over UDP-transport for the bearer traffic (real-time audio stream) with other Skinny clients or an H.323 terminal. SCCP is a stimulus-based protocol and is designed as a communications protocol for hardware endpoints and other embedded systems, with significant CPU and memory constraints. 

SKINNY/SCCP Boot Procedure
--------------------------
SEP001122334455.cnf.xml -> which we call a sepfile, is downloaded by the phone during bootup.
this file contains all the information a phone needs to start and find the asterisk server (ip-address / port:2000) and some more settings. It does however not contain the lines (extensions) which need to be assigned to the buttons on the phone. This information is provided by chan_sccp during phone registration.

chan_sccp get's the button/line assingment information from the sccp.conf (or sccp_hardware.conf/sccp_device.conf) or from the realtime database tables (sccpdevice, sccpline and buttonconfig).
Both the sepfile and the chan_sccp configuration are required for a phone to boot and subsequently register extensions on the phone.

Note: This does not compare with the way cisco phones work when they have the sip firmware installed on them (ie use the sip protocol instead of the skinny/sccp protocol). When the sip firmware is installed, the phone will get all it's information from the sepfile (xml file). In this case the sep file would contain line/extension and button assingment information.

Links:
======
https://www.encrypted.at/cisco-ip-phones-on-asterisk-with-chan-sccp/