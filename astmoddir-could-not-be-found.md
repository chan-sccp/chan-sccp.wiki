If you are running into this error/warning message when running ./configure:

> astmoddir could not be found in /etc/asterisk/asterisk.conf (your asterisk.conf file is faulty or not readable). Note: Path separators use '=>', not '='

You most likely are running a really really old version of asterisk with a broken asterisk.conf file, or you are using some distro based version of FreePBX which comes with this same broken asterisk.conf file.

Edit /etc/asterisk/modules.conf and replace the '=' with '=>' in all the directory entries, like:
```
[directories](!)
astetcdir = /etc/asterisk
astmoddir = /usr/lib/asterisk/modules/
astvarlibdir = /usr/lib
astdbdir = /var/lib/asterisk
astkeydir = /var/lib/asterisk
astdatadir = /var/lib/asterisk
astagidir = /var/lib/asterisk/agi-bin
astspooldir = /var/spool/asterisk
astrundir = /var/run/asterisk
astlogdir = /var/log/asterisk
astsbindir = /usr/sbin
```
with:
```
[directories](!)
astetcdir => /etc/asterisk
astmoddir => /usr/lib/asterisk/modules/
astvarlibdir => /usr/lib
astdbdir => /var/lib/asterisk
astkeydir => /var/lib/asterisk
astdatadir => /var/lib/asterisk
astagidir => /var/lib/asterisk/agi-bin
astspooldir => /var/spool/asterisk
astrundir => /var/run/asterisk
astlogdir => /var/log/asterisk
astsbindir => /usr/sbin
```
Do not copy and paste this, but manually replace the '=' with '=>' only for the directory entries. You don't want to copy/paste because the path names could be different.

If you compiled asterisk from source, you can copy the asterisk.conf file from /usr/src/asterisk-xxxxx/configs/samples/asterisk.conf to rectify the issue. If not, and you notice that some of the entries above are missing from your file, then please add them and check the paths.

After this rerun ./configure.