**Configuration of chan-sccp-b for IPv6**

This assumes you are using a linux system as your router and refers to linux configuration files and packages.

IPv6 configuration takes two parts:
    1) The router discovery (RA); and
    2) The DNS / options configuration.

To configure RA, we use *radvd*. A basic */etc/radvd.conf* file follows:
~~~~
interface eth0
{
        AdvSendAdvert                   on;
        MinRtrAdvInterval               60;
        MaxRtrAdvInterval               180;

        ## Use DHCPv6 for extra details...
        AdvManagedFlag                  on;
        AdvOtherConfigFlag              on;

        prefix 2000:1:2:3::/64
        {
                AdvOnLink               on;
                AdvAutonomous           off;
                AdvRouterAddr           on;
        };

        RDNSS 2000:1:2:3::1
        {
                AdvRDNSSLifetime 200;
        };
};
~~~~

Linux will successfully auto-configure itself for IPv6 based on purely the above. Windows and Cisco phones (and possibly others) will require additional configuration for them to work - specifcally to assign DNS servers etc.

For this, I've used the ISC DHCP server. A sample */etc/dhcp/dhcpd6.conf* follows:
~~~~
# Enable RFC 5007 support (same than for DHCPv4)
allow leasequery;

option dhcp6.preference 255;
option dhcp6.domain-search "example.com";

## Cisco TFTP Server declaration:
option space ciscovoip code width 2 length width 2;
option vsio.ciscovoip code 9 = encapsulate ciscovoip;
option ciscovoip.tftp-servers code 1 = array of ip6-address;

# The path of the lease file
dhcpv6-lease-file-name "/var/lib/dhcpd/dhcpd6.leases";

subnet6 2000:1:2:3::/64 {
        range6          2000:1:2:3::/64;
        range6          2000:1:2:3::/64 temporary;

        option          dhcp6.name-servers      2000:1:2:3::1;
        option          dhcp6.sntp-servers      2000:1:2:3::1;
        option          ciscovoip.tftp-servers  2000:1:2:3::1;
}
~~~~

On the asterisk server, you need to ensure that */etc/asterisk/sccp.conf* is configured to listen on an IPv6 port. To do this, ensure you set **bindaddr = ::**. Which will allow both ipv4 and ipv6 connection on any address and any interface.

The sample phone configuration can be found follows (and is availble in the source repo at /conf/tftp/SEP0000000000.cnf.xml_ipv6_template):
[[include repo=code path=trunk/conf/tftp/SEP0000000000.cnf.xml_ipv6_template]]