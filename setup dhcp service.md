Setting up a DHCP Service
=========================

Cisco phones will request dhcp parameter 150 or 66 to retrieve the tftp server information during the dhcp request. On most dhcp server you will have to add this parameter, because it is not in the default set of parameters.

Dhcpd example
-------------

dhcpd.conf:

<pre>
option cisco-tftp code 150 = array of ip-address;

subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.128 192.168.100.200;
    default-lease-time 86400;
    max-lease-time 172800;
    option domain-name-servers 192.168.100.2;
    option routers 192.168.100.1;
    option cisco-tftp 192.168.100.2;
}
host phone1 {
    hardware ethernet 00:0c:ce:3a:88:ca;
    fixed-address 192.168.100.100;
    option cisco-tftp 192.168.100.2;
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