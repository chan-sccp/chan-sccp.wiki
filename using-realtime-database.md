## NOTE: If you're using a modern version of sccp_manager, it will automatically set up the Realtime Database for you. This information is meant for anyone using an older version, (or not running sccp_manager).

MySQL
-----------
/etc/asterisk/res_config_mysql.conf:

    [asterisk]
    dbname = asterisk
    dbuser = asterisk                                       ; The user name specific to your implementation, asterisk or freepbxuser, etc.
    dbpass = asterisk_password
    ;dbhost = 10.11.12.13
    ;dbport = 3306
    dbsock = /var/lib/mysql/mysql.sock                      ; Either use dbsock or dbhost/dbport combination. 
                                                            ; dbsock is preferred when the database is on the local machine
                                                            ; The location of mysql.sock may vary from system to system (please check)
    requirements = warn                                     ; Needs to be specified since asterisk 1.8, cannot be left out 

To load the sample database schema into the database do:

mysql -p asterisk < [conf/mysql-v5_enum.sql](../blob/develop/conf/mysql-v5_enum.sql)

*Note: To upgrade from a previous database version checkout trunk/conf/database_updates*

*Note: Buttondefinitions are now stored in a seperate table called 'buttonconfig'*

PostgreSQL
----------

/etc/asterisk/res_pgsql.conf:

    [general]
    ;dbhost = 10.11.12.13
    ;dbport = 5432
    dbsock = /tmp                                   ; Either use dbsock or dbhost/dbport combination. 
                                                    ; dbsock is preferred when the database is on the local machine
                                                    ; The location of postgresql socket may vary from system to system (please check)
    requirements = warn                                       ; Needs to be specified since asterisk 1.8, cannot be left out
    [asterisk]
    dbname = asterisk
    dbuser = asterisk
    dbpass = password

To load the sample database schema into the database do:

postgresql asterisk < [conf/postgres.sql](../blob/develop/conf/postgres.sql)

*Note: To upgrade from a previous database version checkout trunk/conf/database_updates*

*Note: Buttondefinitions are now stored in a seperate table called 'buttonconfig'.*

SQLite3 (Supported by asterisk >= 11)
-------

/etc/asterisk/res_config_sqlite3.conf:

    [general]
    dbfile => /var/lib/asterisk/realtime.sqlite3
    debug = yes
    batch = 1000
    requirements = warn

To load the sample database schema into the database do:

 sqlite3 /var/lib/asterisk/realtime.sqlite3 < [conf/sqlite3.sql](../blob/develop/conf/sqlite3.sql)

*Note: Buttondefinitions are now stored in a seperate table called 'buttonconfig'*

Table Extensibility
-------------
The sql files used above contain a possible sample database that you can use. You are however free to add/remove fields that exist in sccp.conf.annotated. Any of them are potential candidates to be included in the sccpdevice and sccpline tables.

Asterisk Configuration for Realtime
------------------------------------

/etc/asterisk/extconfig.conf: 
**for mysql:**

    [settings]
    ; [alias] => [driver],[dbsection],[dbtablename]   ; note: we need to use '=>' instead of '='
    sccpdevice => mysql,asterisk,sccpdeviceconfig     ; note: using sccpdeviceconfig view instead of sccpdevice
    sccpline => mysql,asterisk,sccpline

**for postgresql:**

    [settings]
    ; [alias] => [driver],[dbsection],[dbtablename]   ; note: we need to use '=>' instead of '='
    sccpdevice => pgsql,asterisk,sccpdeviceconfig     ; note: using sccpdeviceconfig view instead of sccpdevice
    sccpline => pgsql,asterisk,sccplines

**for sqlite3:**

    [settings]
    ; [alias] => [driver],[dbsection],[dbtablename]    ; note: we need to use '=>' instead of '='
    sccpdevice => sqlite3,asterisk,sccpdeviceconfig    ; note: using sccpdeviceconfig view instead of sccpdevice
    sccpline => sqlite3,asterisk,sccplines

Clarification:
- The 'alias' above is what chan-sccp (sccp.conf) used to look up where to find the realtime table.
- The 'driver' tells asterisk (extconfig) which driver should be used to access the database. This also determines which res_config_xxxx file is used.
- The 'dbsection' refers to the section name within the res_config_xxxx file. Note, This MUST match from res_config_xxxx
- The 'dbtablename' is the name within the database that should be associated with this alias.

Chan-sccp-b Configuration for Realtime
------------------------------------
/etc/asterisk/sccp.conf:

    [general]
    ....
    devicetable=sccpdevice                            ; datebasetable for devices
    linetable=sccpline                                ; datebasetable for lines

Loading information into the tables
-----------------------------------

Connect to your database (Please adapt to the database being used):

    insert into sccpdevices (type,description,tzoffset,mwilamp,mwioncall,pickupexten,pickupmodeanswer,privacy,name) values ("7975","My 1st Phone",0,"outofband","on","on","on","on","full","SEP010102030404");

    insert into sccplines (pin,label,description,context,incominglimit,transfer,mailbox,vmnum,cid_name,cid_num,trnsfvm,secondary_dialtone_digits,secondary_dialtone_tone,musicclass,language,accountcode,audio_tos,audio_cos,video_tos,video_cos,echocancel,silencesuppression,callgroup,pickupgroup,amaflags,setvar,name) VALUES("212", "Line 121", "Line 121", "internal", 2, "on", "121", "88121", "My Name", "121", "89121", "10", "0x22", "default", "en", 121, "0xB8", 6, "0x88", 5, "on", "off", "1,3-5", "3-5", "", "", "121");

    insert into buttonconfig (device,instance,type,name,options) VALUES("SEP010102030404",0,"line",121,'121-linelabel');  
    -- buttonconfig.device='SEP010102030404' points at sccpdevice.name='SEP010102030404'
    -- buttonconfig.instance starts at 0
    -- buttonconfig.type should be one of 'line', 'speeddial', 'service', 'feature', 'empty', following the same order as button entries in sccp.conf
    -- buttonconfig.name=121 points at sccpline.name==121

    insert into buttonconfig (device,instance,type,name,options) VALUES("SEP010102030404",1,"speeddial","friend","122,122@hints");
    insert into buttonconfig (device,instance,type,name,options) VALUES("SEP010102030404",2,"feature","dnd","busy");
    insert into buttonconfig (device,instance,type,name,options) VALUES("SEP010102030404",3,"feature","cfwdbusy","122");

Using Realtime Database
-----------------------

Devices / Lines and Buttonconfigs are now loaded from the database. If you add a device to the sccpdevice table it will automatically be read during the device registration fase. No need to unload/load the chan_sccp module.

When you change any information in the database for a specific device which you want to reset to update it's status. You can use the standard asterisk realtime function to reload information

    realtime load sccpdevice name SEP010102030404 

or

    realtime load sccpline name 123
    sccp reset SEP010102030404
or

    sccp restart SEP010102030404

Note1: Checking
------
During the first time you set this up, you can 

queries the database directly using:

    select * from sccpdevice;
    select * from sccpline;
    select * from buttonconfig;
    select * from sccpdeviceconfig;

*make sure the last query contains the buttons you defined for this device in a comma seperated field called 'button'*

use realtime queries like:

    realtime load sccpdevice name SEP01010203040
    realtime load sccpline name 123

To check and make sure, realtime information is loaded correctly

The move forward and reload chan-sccp-b. Wait for the device to register and check using:

    sccp show devices
    sccp show device XXXX
    sccp show lines
    sccp show line XXXX

Note2: sccpdeviceconfig View
------
If you change/add/remove any columns from the sccpdevice table (alter table), you will have to drop and recreate the sccpdeviceconfig view, for it to pick up the new/altered columns. If you do not do this, you will not see any of the new fields within chan-sccp-b.

Note3: Relationships between the tables
------
buttonconfig.device -> sccpdevice.name
buttonconfig.name -> sccpline.name  (in case buttonconfig.type==line)
sccpdeviceconfig.id -> device.id
sccpdeviceconfig.button -> concatenation of buttonconfig entries for this device

Make sure you understand these relations, so that you know what to look for in Note1.