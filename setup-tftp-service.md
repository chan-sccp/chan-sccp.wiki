Following config examples use /data/tftpboot as their tftp root directory.

atftpd
------
### SuSE / RedHat
/etc/sysconfig/atftpd

    ATFTPD_OPTIONS="--logfile /var/log/atftpd/atftp.log "
    ATFTPD_USE_INETD="no"
    ATFTPD_DIRECTORY="/data/tftpboot"

### debian
/etc/default/atftpd

    USE_INETD=false
    OPTIONS="--daemon --tftpd-timeout=300 --retry-timeout=5 --mcast-port=1758 --mcast addr=239.239.239.0-255 --mcast-ttl=1 --maxthread=10 --verbose=5 --logfile=/var/log/atftpd.log /data/tftpboot "

### init.d
cat /etc/init.d/atftpd

    /usr/sbin/atftpd --daemon --tftpd-timeout=300 --retry-timeout=5 --mcast-port=1758 --mcast addr=239.239.239.0-255 --mcast-ttl=1 --maxthread=10 --verbose=5 --logfile=/var/log/atftpd.log /data/tftpboot

dnsmasq
-------
If you like you can use dnsmasqs' built-in TFTP server by setting in /etc/dnsmasq.conf:

    enable-tftp
    tftp-root=/data/tftpboot

inetd & in.tftpd
-----------------
/etc/inetd.conf

    tftp		dgram	udp4	wait	nobody /usr/sbin/tcpd /usr/sbin/in.tftpd /data/tftpboot

xinetd & in.tftpd
-----------------
Install 
* Centos

    yum install tftp tftp-server* xinetd*

/etc/xinetd.d/tftpd

    service tftp
    {
        id              = tftp
        socket_type     = dgram
        protocol        = udp
        user            = root
        wait            = no
        disable         = no
        server          = /usr/sbin/in.tftpd
        server_args     = /data/tftpboot
        FLAGS           = IPv6 IPv4
    }

Firewall
-----------------
Centos 7:

    firewall-cmd --zone=public --add-service=tftp --permanent
    firewall-cmd --reload

Read more about Provisioning / TFTP and XML files here:
- [Provisioning via http(6970)](Uploading-XML-files-to-telephones#http)
- [Uploading XML files to telephones](Uploading-XML-files-to-telephones)
- [setup tftpboot directory](setup-tftpboot-directory)