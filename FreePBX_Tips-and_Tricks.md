Realtime Options
----------------
To quickly change speeddials or other display elements on your SCCP connected phone, make your changes to the real-time database defined in sccp.conf.  Update the tables identified in the sccp.conf file directives "devicetable=" and "linetable=". Note that once you set up the real-time database, you should not use the same definitions for devices and lines in the sccp.conf. Unpredictable results are likely if you have different options specified in both locations.

Be sure to update the appropriate res_\*mysql.conf file to connect the realtime engine to the changes in the extconfig.conf file.

    echo "sccpdevice => mysql,asterisk,sccpdevice" \>\> /etc/asterisk/extconfig.conf
    echo "sccpline => mysql,asterisk,sccpline" \>\> /etc/asterisk/extconfig.conf
    mysql -p asterisk < /usr/src/chan-sccp-b/conf/mysql-v5.sql

This information may need to change with FreePBX 13.

One-way audio after coming off hold
-----------------------------------
From time to time, people will experience a problem with one-way or no audio after coming back from "on-hold" or "in-queue".  This problem can be traced to the fact that most sound files for Music On Hold and Announcements are stored as GSM files, but SCCP doesn't support GSM codecs natively.  The solution to the problem is to transcode your sound files into the format(s) you use.  For people in the US, the default should be "U-Law" and for everyone else, the default is "A-Law".
<pre>
#!/bin/sh
#
# Convert Music On Hold to native codecs.
#
for y in ulaw alaw
do 
    for x in /var/lib/asterisk/moh/*.gsm; 
    do 
        asterisk -rx "file convert $x /var/lib/asterisk/moh/`basename $x .gsm`.$y"; 
    done
done
</pre>
Note that production systems should always statically transcode their files (when possible) to minimize transcoding on the fly.

