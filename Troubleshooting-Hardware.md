This section is meant to provide some helpful hints when troubleshooting a variety of software/hardware issues.

- - -
SCCP Phone Is Unprovisioned or Is Unable to Obtain an IP Address
-------
To determine why a phone is unprovisioned or unable to obtain an IP address, perform the following tasks as necessary:

* If you are using DHCP to configure the phone, verify that you are setting the "Next-Server" address correctly. This entry should point at your TFTP server for your phones, which may or may not be the same as the rest of your network devices. 
* Most Cisco phones require TFTP host information via 'non-standard' DHCP options. Make sure your DHCP server is providing TFTP options 150 and 66 to the phone. The method for this varies within DHCP servers. For example, the ISC DHCP server uses "option voip-tftp-server code 150 = ip-address;" to set the option, then uses "option voip-tftp-server xxx.xxx.xxx.xxx;" to set the option in the phone definition.
* Verify that the SCCP phone network parameters are properly configured and the phone is obtaining the proper IP addressing information (IP address, subnet mask, default gateway, TFTP server, and so forth.).
* If using TFTP to download configuration files, verify that the XMLDefault.cnf.xml file and/or the phone-specific configuration file: SEP\[mac\].cnf.xml (where mac is the MAC address of the phone) exist and are configured correctly. A faulty XMLDefault.cnf.xml (or SEP\[mac\].cnf.xml) file can cause your phone to appear to be rejecting the IP address assigned by DHCP. Run the program 'xmllint' against your XML configuration file to verify that there are no fatal errors in the file.
* Verify that the TFTP server is working properly. You could check by using a tftp client from the same subnet and vlan as the phone. During testing, running the TFTP program using the '-v' option will increase logging to /var/log/messages.
* Press the Settings button, select Status, and then Status Messages to view messages for missing files or other errors. If the Status screen shows the name of the config XML file and nothing else, there is a problem in that file.
* If the DHCP server has an IP subnet mask that is different from the one for the SCCP phone, verify that "ip helper-address" address is enabled on the local router.
* Make sure that the firmware files, ie P003\[xxyy.bin\] (where xx is the version number and yy is the subversion number) or SCCP\[xx.y-y-z\].loads (where xx is the model number and y-y the firmware version and z the revision) were downloaded from your/the firmware provider in binary format. 
* Running the TFTP program in verbose mode will tell you the names of the files that the phone is trying to download. Verify that the program names in your TFTP directory match the files the phone is trying to download exactly.
* There are SCCP and SIP image files for most Cisco phones. Be sure you are using the correct files for your application. All SIP files start with "P0S" and SCCP files start with "P00".

Troubleshooting using a pc as a standin replacement for a SCCP phone:

* Unplug the phone from it's UTP connection and plug in the PC instead
* Set the PC's interface to DHCP and provide it with the same VLAN information (if vlan's are used)
* You PC should now get an IP-Address provided by your DHCP server
* Check if you can pull all the files required by the phone via a tftp client from this PC, to check the access path to the tftp server
* Use an xmllint tool to check the validity of the XML files you have downloaded
* Use telnet ???.???.???.??? 2000 to connect to the asterisk server to verify connectivity to the PBX and the availability of the Chan-sccp-b module.

- - -
Outbound Calls Cannot Be Placed from a SCCP Phone
-------
If a call cannot be placed from a SCCP phone, perform the following tasks as necessary:

* Verify that the SCCP phone network configuration IP address parameters have been correctly entered or received from a DHCP server.
* Verify that the Asterisk server used by the phone is working properly.
* Verify that the chan-sccp-b module has been loaded correct and does respond to commands like 'sccp show version'
* Verify that the context used by the sccp line does exist and contains either the destination tried or includes the context that contains the destination. You can try adding a simple test extension to the context used to see if that is reachable.
* When trying to reach a device using a different channel type (like SIP/IAX for example), make sure this channel driver is loaded and the device reachable / connected. If not follow their troubleshooting guidelines.
* Set 'sccp debug core, pbx' and review the logging produced.

- - -
Inbound Calls Cannot Be Received on a SCCP Phone
-------
If inbound calls cannot be received on a SCCP phone, perform the following tasks as necessary:

* Verify that the extension is available in your dialplan
* Verify that the context in which the extension exists, is reachable from the context you are trying to dial from
* Verify that the phone is registered to the Asterisk PBX. During registration the server name is displayed on the LCD and you can check the Setting to make sure it is connected to the right PBX. If you have setup a hint for this extension, using the 'core show hints' command should show the device as 'Idle', instead of 'Unavailable'.

- - -
Poor Voice Quality on the SCCP Phone
-------
If a call's voice quality is compromised on the SCCP phone, perform the following tasks as necessary:

* Check the network path for errors, packet drops, loss, loops, and so forth.
* Verify that the ToS level for the media stream being used has been correctly set (through the tos_media parameter in the configuration file).
* Verify that the SCCP phone is plugged into a switch rather than a hub to avoid excessive collisions and packet loss.
* Ensure that there is enough bandwidth on the network for the selected codec (especially for calls over a WAN).
* Determine whether the problem occurs with the handset, headset, or speaker phone, or with all of them. 
* Press the i or ? button twice on the phone during the call to view realtime transferring and receiving call statistics.
* Start Collecting the [Call Quality Statistics] to get a better picture.

- - -
DTMF Digits Do Not Function Properly
-------
If DTMF digits are not functioning properly, perform the following tasks as necessary:

* If out-of-bound signalling through the Audio/Video Transport (AVT) tone method has been enabled (through the dtmfmode=outofband or dtmfmode=auto configuration file parameter), verify that the remote device supports AVT tones (as defined in RFC 2833). If AVT tones have been enabled and the remote device does not support AVT tones, check for packet loss in the end-to-end path.
* Find out which codec is being used. Lower bandwidth codecs yield poorer results if AVT tones are not supported because the DTMF digits are carried in audio. Try switching to dtmfmode=out-of-band or rather dtmfmode=auto if possible.
* Verify the length of the tones being created. The tone must have a minimum signal duration of 40 ms with signalling velocity (tone and pause) of no less than 93 ms (as defined in RFC 2833).

- - -
SCCP Phones Do Not Work When Plugged into a POE Switch
-------
If the SCCP phones do not work when plugged into a line-powered / POE switch, perform the following tasks:

* Verify that the phone is running version 2.0 or higher firmware. (Line-powered/POE support was not available in version 1.0.)
* Verify that the network media type Network Settings parameter is set to auto-negotiation (auto). 
* Verify the type and voltage of the POE connection. Older Cisco phones (refered to as pre-standard) phones will only work with Cisco 'pre-standard' POE switches or power injectors. Also, different POE switches provide different power levels (48 volts and 12 volts being the most common). 

- - -
Reset phone to Factory Settings
-------
* Native (CNU Based):
    * [[790X & 7912 Series]]
    * [[7940 & 7960 Series]]
* Java Based:
    * [[69XX Series]]
    * [[791X & 797X Series]]
    * [[SPA Series]]

- - -
Using the Aux port for Terminal Access (Console Port)
-------
This last part is not for the faint of heart. For some in-depth debugging it is possible to gain direct access to debug output on the phone, using a custom RJ-11 to RJ-45 Cable.

Excerpt:
In addition to the features listed above, the EIA/TIA-232 (RS-232) port located on the back of the Cisco SIP IP phone 7960 is a console port and can be used to gather debug information.

The EIA/TIA-232 port is password-protected and requires a custom RJ-11-to-RJ-45 cable.

Note: For a PC connection, the RJ-45 connection needs a DB-9 female DTE adapter or an RJ-45 crossover cable for an octal async connection. You must enter the password "cisco", which must be entered to enable any output to be seen via the EIA/TIA-232 port. The connection baud rate, parity, start bits, and stop bits are 9600, N, 8, and 1.

EIA/TIA-232/RJ11 (Aux) port Pin-Out:

RJ11 (Back)

     ________
    | 123456 |
    |_......_|
       |__|

| Pin | Abbr | Description   |
| :---| :--- | :------------ |
| 1   | NC   | Not Connected |
| 2   | TxD  | Transmit Data |
| 3   | GND  | Ground        |
| 4   | RxD  | Receive Data  |
| 5   | GND  | Ground        |
| 6   | NC   | Not Connected |

9 Pin D-Sub (Back)

      _____________
    1 \ o o o o o / 5
    6  \ o o o o /  9
        ---------

| Pin | Abbr | Description         |
| :---| :--- | :------------------ |
| 1   | DCD  | Data Carrier Detect |
| 2   | RxD  | Receive Data        |
| 3   | TxD  | Transmit Data       |
| 4   | DTR  | Data Terminal Ready |
| 5   | GND  | Ground              |
| 6   | DSR  | Data Set Ready      |
| 7   | RTS  | Request to Send     |
| 8   | CTS  | Clear To Send       |
| 9   | RI   | RingIndicator       |


The All-in-One, ie: RJ-11-to-DB-9 (female) Cross Cable:

| RJ-11          | 9 Pin D-SUB     |
| :------------- | :-------------- |
| 2 (RxD)        | 3  (TxD)        | 
| 3 (GND)        | 5  (GND)        | 
| 4 (TxD)        | 2  (RxD)        | 


You can also use a standard Cisco Adapter, if you have one lying around. In that case you need to build the RJ-11-to-RJ-45 cross-over cable. This is also referred to as a "null modem" cable.

RJ-11-to-RJ-45:

| RJ-11 or RJ-12 | RJ-45           |
| :------------- | :-------------- |
| 2 (RxD)        | 6 (TxD)         |
| 3 (GND)        | 4 (GND)         |
| 4 (TxD)        | 3 (RxD)         |

RJ-45-to-DB-9 (female)   (You can re-use a standard Cisco Switch Console Cable/Convertor):

| RJ-45          | 9 Pin D-SUB     |
| :------------- | :-------------- |
| 3 RxD          | 2  RxD          | 
| 6 TxD          | 3  TxD          | 
| 7              | 4  DTR          | 
| 4 GND          | 5  GND          | 
| 5 GND          | 5  GND          | 
| 2              | 6  DSR          | 
| 8              | 7  RTS          | 
| 1              | 8  CTS          | 

To use the console port, use a custom cable to connect the EIA/TIA-232 port to a PC.

To connect the console port, complete the following tasks:

1. Insert the RJ-11 end of the null modem cable into the EIA/TIA-232 port on the back of the phone.
2. Use an RJ-45-to-DB-9 female DTE adapter (labeled TERMINAL) to connect the console port to a PC running terminal emulation software.
3. Insert the RJ-45 end of the null modem cable into the DTE adapter.
4. From the console terminal, start the terminal emulation program.
5. Type "cisco". A prompt is displayed. 
6. At the prompt, you can issue the following commands to assist you in troubleshooting and debugging the phone: 
    * "debug error": Displays error messages that are occurring in the call flow process
    * "debug sccp" / "debug sip": Enables you to view a text display of a call flow 
If the 'telnet' port on the phone is enabled, you can log into the phone using telnet. Remember that the telnet port automatically shuts down after five minutes of inactivity and will not restart until the phone is restarted.

Sources:
http://www.hardwarebook.info/Cisco_Console_%289%29
http://www.connectzone.com/cab-7960-cons.html

- - -
7912G Rebooting aster Successfull Registration
-------
See [7912G Keeps Rebooting](Troubleshooting: 7912G Keeps Rebooting event after Successfull Registration) even after Successfull Registration.