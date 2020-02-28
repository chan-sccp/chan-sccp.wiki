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