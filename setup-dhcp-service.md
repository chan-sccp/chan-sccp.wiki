DHCP is a service provided by most server operating systems, which automatically assigns IP addresses to devices on the network. SCCP Phones are DHCP-enabled by default. If DHCP is not in use, use the settings button on the phone to disable DHCP and manually configure the IP address of the phone and the TFTP server address. Disabling DHCP and manually configuring the IP addresses prevents mobility of the phone. Assuming DHCP, DNS, and TFTP services are running, the phone goes through the following sequence of events to register initially with an Asterisk node:

Cisco phones will request dhcp parameter 150 or 66 to retrieve the tftp server information during the dhcp request. On most dhcp server you will have to add this parameter, because it is not in the default set of parameters.

1. The phone requests an IP address from the DHCP service.
2. As part of the DHCP response, the DHCP server returns the TFTP server address to the phone. The TFTP address can include two TFTP servers for redundancy. If the phone encounters a TFTP timeout, it will try the other TFTP address. The phone supports redundancy through static configuration on the phone, through DHCP option 150, and through DNS resolution. IP phones have an order of preference that they use to select the address of the TFTP server. If the phone receives conflicting or confusing information from the DHCP server, the phone uses the following sequence to determine what information is valid:
    * You can configure the phone with a TFTP server address through the phone configuration. This manually configured address overrides the TFTP address sent by the DHCP server.
    * If a phone does not receive a TFTP server address from the DHCP server (either via Option 150 or Option 66), the phone will attempt to resolve the DNS name CiscoCM1. It is not necessary to name the TFTP server CiscoCM1, but you must enter a DNS name record to associate CiscoCM1 with the address or name of the TFTP server. This name can resolve to multiple addresses. The phone uses the first two addresses to populate the TFTP Server 1 and TFTP Server 2 fields.
    * The phone uses the site-specific Option 150. This option is a list of 32-bit IP addresses. The phone uses the first two addresses to populate the TFTP Server 1 and TFTP Server 2 fields.
    * The phone uses the value of Next-Server in the boot process. This DHCP configuration parameter has traditionally been used as the address of the TFTP server. When configuring BOOTP servers, this field is typically referred to as the address of the TFTP server. This information is returned in the siaddr field of the DHCP header.
    * The phone also accepts the Optional Server Name parameter. This DHCP configuration parameter is the DNS name of a TFTP server. This Optional Server Name field can contain a DNS name or a dotted-decimal IP address. Additionally, this name can resolve to multiple addresses. The phone uses the first two addresses to populate the TFTP Server 1 and TFTP Server 2 fields.
    * The phone accepts Option 066, which is the name of the boot server. Option 066 normally replaces the Optional Server Name field when option overloading occurs. This Optional Server Name field can contain a DNS name or a dotted-decimal IP address.

  After the phone receives the TFTP address, the phone requests its configuration information from the [TFTP server](setup-tftp-service). New/Java phone will actually check if there is a HTTP server on that server listening on port 6970 from which they will pull their configuration file(s) before checking to see if they can reach the tftp server. [More about http 6970](Uploading-XML-files-to-telephones#http)

  The configuration information includes a prioritized list of up to three CallManager nodes. The configuration information is in the form of an Extensible Markup Language (XML) file (ie: the cnf.xml file). The XML file contains additional information, including the phone load version.

  After the phone receives the TFTP address, the phone requests its configuration information from the [TFTP server](setup-tftp-service). The configuration information includes a prioritized list of up to three CallManager nodes. The configuration information is in the form of an Extensible Markup Language (XML) file (ie: the cnf.xml file). The XML file contains additional information, including the phone load version.
3. The phone establishes communication with the highest CallManager node in the prioritized list and sends a registration request. If the phone requested a configuration (.cnf) file and not an XML file, the phone also sends a version request and checks the phone load version. If the phone firmware version matches the current phone firmware version, the phone continues with the registration process. If the phone needs a new firmware version, the phone aborts the registration process and downloads a new version of the phone firmware from the TFTP server. After the phone loads the new firmware, the phone restarts the registration process. If the phone processed an XML file for the configuration information, the version has already been verified and is not requested from CallManager.
4. When the phone successfully registers, the DHCP and TFTP communications are not repeated unless the phone experiences a hard reset through a power off/on sequence or by a reset from CallManager Administration or experiences a TFTP timeout.

> If the phone encounters a TFTP timeout, the phone alternates between TFTP Server 1 and TFTP Server 2. The phone continues using the selected server as long as it is available. If the phone resets, the initial TFTP attempt is to TFTP Server 1.

Dhcpd example
-------------
dhcpd.conf:

<pre>
# Option 66 is build in and pointed to using next-server
# By using next-server it will be used for 
# both tftp and http on port 6970

# the option code 150 has to be added manually
# before it can be used/referred to below.
option cisco-tftp code 150 = array of ip-address;

subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.128 192.168.100.200;
    default-lease-time 86400;
    max-lease-time 172800;
    option domain-name-servers 192.168.100.2;
    option routers 192.168.100.1;
    option cisco-tftp 192.168.100.2;
    next-server 192.168.100.2;                      # this is the 66 option
}
host phone1 {
    hardware ethernet 00:0c:ce:3a:88:ca;
    fixed-address 192.168.100.100;
    option cisco-tftp 192.168.100.2;
    next-server 192.168.100.2;                      # this is the 66 option
}
</pre>


An example for dnsmasq
----------------------

Add these two entries to /etc/dnsmasq.conf:

    dhcp-option=66,LOCAL_TFTPD_IP
    dhcp-option=150,LOCAL_TFTPD_IP

Note: when setting the TFT server using command line parameters, don't use extra (escaped) quotes: small part in /etc/init.d/dnsmasq (uncomment the args to enable the config file mentioned above

    args="-K -F $START,$END,$NETMASK --dhcp-option=66,${ipaddr} --dhcp option=150,${ipaddr}"

If you like you can use the built-in TFTP server by setting in /etc/dnsmasq.conf:

    enable-tftp
    tftp-root=/data/tftpboot


Microsoft dhcp example
----------------------
Define Other DHCP Scope Options in Windows 2003 DHCP server.

In Windows 2003 Server right-click the server node on the DHCP MMC and choose Set Predefined Options 2.

In Windows 2008 (R2) server right click the IPv4 icon and choose Set Predefined Options 2

When the Predefined Options and Values window comes up, click Add;

* When the Options Type window comes up, type a name for the option such as “TFTP Server for Cisco IP Phones”. 
* On the Data Type drop-down menu, select IP Address.
* On the Code text field, enter 150.
* On the Description text field, type a description for the scope, such as “Used by Cisco IP Phones”. 
* Check the box next to Array
* Click OK twice.