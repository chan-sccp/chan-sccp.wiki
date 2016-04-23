Setup asterisk
==============

(See also [Beginning Asterisk](https://wiki.asterisk.org/wiki/display/AST/Beginning+Asterisk))

Loading chan-sccp-b Module
--------------------------
To make sure that the chan_sccp.so module can be loaded you have to make sure that chan_skinny.so does not get loaded, because the use the same port to listen on. You can do so by editing /etc/asterisk/modules.conf and inserting:

    noload => chan_skinny.so

Without this entry both modules will get loaded and you will receive an error message in the message log, stating that chan_sccp.so has failed to load.

Pointers to write about
--------

### Asterisk dump core

(see /etc/asterisk/asterisk.conf)

    dumpcore = yes

### Asterisk debug logging

(see /etc/asterisk/logger.conf)

    rotate = yes

### Firewall / rtp / nat

(see /etc/asterisk/rtp.conf)

* one-way audio
* port forwarding

