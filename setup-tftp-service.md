Setting up a TFTP Service
=========================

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

Tip: Java Phones and Provisioning over http:
-----
To speed up restarting Java Based phones, you need to know that they will try to download firmware files via http on port 6970 before connecting to the tftp server. If you do not provide an http server on this port, the device have to wait for the http request to timeout, which can take some time. makeing the restart on these devices slow. Just start a new http service on 6970 and point it at the same tftpboot directory to speed things up.