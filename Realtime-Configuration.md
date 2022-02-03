## NOTE: If you're using a modern version of sccp_manager, it will automatically set up the Realtime Database for you. This information is meant for anyone using an older version, (or not running sccp_manager).

Saving the configuration in some kind of online storage like postgresql, mysql or ldap instead of a file, that is what asterisk calls a realtime configuration. Because the settings can be recalled in realtime. If you have compiled you asterisk server with support for postgresql, mysql or sqlite(3), then you can store the line and device configuration in one of these databases. Underneath you will find setup examples for all of these databases.

There are several advantages to using a realtime setup, namely:

* Easier maintenance of devices, lines and buttonconfigurations
* No need to use sccp reload, when only one or two devices have changed
* Changes to the device/line configuration will automatically be pickup up when a device (re-)registers

Commands that you can use to deal with realtime devices:

* sccp reload force
* sccp reload device SEP0012345676
* sccp reload line 1111
* sccp reset SEP0012345676
* sccp restart SEP0012345676
 
SCCP Setup
----------
Before following the information below, do check out the ./conf directory in the source distribution, it will contain exact example files tailored to the version you are using. These might be a better fit than the example presented below.

To use realtime entries the only thing you need in the sccp.conf \[general\] sections is:

```
[general]
....
devicetable=sccpdevice           ; note these are the default values for these two entries, so you can just leave them out.
linetable=sccpline
....
```

Referring to the entries in /etc/asterisk/extconfig.conf, not the actual table names in the database.

DB Specific Setup
-----------------

### Postgresql

Edit /etc/asterisk/res_pgsql.conf

    [general]
    ; Either use dbsock or dbhost/dbport combination.
    ; dbsock is preferred when the database is on the local machine
    ; The location of postgresql socket may vary from system to system (please check)
    ;dbhost=10.11.12.13
    ;dbport=5432
    dbsock = /tmp 
    requirements = warn ; Needs to be specified since asterisk 1.8, cannot be left out
    
    [myastdb]
    dbname = asterisk
    dbuser = asterisk
    dbpass = password

Read ./conf/postgresql.sql into your pre-created postgresql database

psql asterisk < [conf/postgres.sql](../blob/develop/conf/postgres.sql)

Which will result in 3 tables:

* sccpdevice
* sccpline
* buttonconfig

And and view called:

* sccpdeviceconfig

You will need to check and update the permissions to read / update tables if you are using a particular username / password to connect to the database, for example:

    grant select, insert, update, delete on *.* to 'asterisk';`

Edit /etc/asterisk/extconfig.conf so that it will contain these entries:

    [settings]
    ;
    ;
    ; [alias] => [driver],[dbsection],[dbtablename]
    sccpdevice => pgsql,myastdb,sccpdeviceconfig               ; Please note use the '=>' instead of '='
    sccpline => pgsql,myastdb,sccpline

Notice that sccpdevice is connected to the sccpdeviceconfig view, not the sccpdevice table. This view returns the aggregate of sccpdevice and buttonconfig.

### Mysql
Depending on your asterisk version you will have to edit 
/etc/asterisk/res_config_mysql.conf(ast1.8+) or /etc/asterisk/res_mysql.conf(ast1.6):

    [general]
    ; Either use dbsock or dbhost/dbport combination.
    ; dbsock is preferred when the database is on the local machine
    ; The location of mysql.sock may vary from system to system (please check)
    
    ;dbhost = 10.11.12.13
    ;dbport = 3306
    dbsock = /var/lib/mysql/mysql.sock 
    
    [myastdb]
    dbname = asterisk
    dbuser = asterisk
    dbpass = asterisk_password

Read ./conf/mysql-v5.sql into your pre-created mysql 5.x database

mysql -p asterisk < [conf/mysql-v5_enum.sql](../blob/develop/conf/mysql-v5_enum.sql)

Which will result in 3 tables:

* sccpdevice
* sccpline
* buttonconfig

And and view called:

* sccpdeviceconfig

Edit /etc/asterisk/extconfig.conf so that it will contain these entries:

    [settings]
    ;
    ;
    ; [alias] => [driver],[dbsection],[dbtablename]
    sccpdevice => mysql,myastdb,sccpdeviceconfig                  ; Please note use the '=>' instead of '='
    sccpline => mysql,myastdb,sccpline

Notice that sccpdevice is connected to the sccpdeviceconfig view, not the sccpdevice table. This view returns the aggregate of sccpdevice and buttonconfig. 

Important: if you change anything in the structure of the sccpdevice or buttonconfig table, that view needs to be updated by recreating it.

(To upgrade from a previous database version checkout ./conf/database_updates directory)

### Sqlite
(Also check ./conf/sqlite3.sql)

Edit /etc/asterisk/res_config_sqlite3.conf

    [myastdb]
    dbfile => /var/lib/asterisk/realtime.sqlite3                 ; Please note use the '=>' to indicate a path
    batch = 1000

Read ./conf/sqlite3.sql into your sqlite 3.x database

sqlite3 /var/lib/asterisk/realtime.sqlite3 < [conf/sqlite3.sql](../blob/develop/conf/sqlite3.sql)

If this database did not already exist, it will be created on the fly. This will result in 3 tables:

* sccpdevice
* sccpline
* buttonconfig

And and view called:

* sccpdeviceconfig

Edit /etc/asterisk/extconfig.conf so that it will contain these entries:

    [settings]
    ;
    ;
    ; [alias] => [driver],[dbsection],[dbtablename]
    sccpdevice => sqlite3,myastdb,sccpdeviceconfig             ; Please note use the '=>' instead of '='
    sccpline => sqlite3,myastdb,sccpline

Notice that sccpdevice is connected to the sccpdeviceconfig view, not the sccpdevice table. This view returns the aggregate of sccpdevice and buttonconfig. 

### Checking Realtime
You can check if realtime is setup correctly and working using the asterisk-cli command line with commands like:

    realtime load sccpdevice name SEP001122334455
    realtime load sccpline id 1234

If both of these queries reflect  the sccpdeviceconfig and sccpline views/tables from the database, then you a ready to check if an sccpdevice can register with the chan_sccp module.

> **Please Note** : That only Registered devices and it's lines will show up in CLI commands like 'sccp show devices', 'sccp show lines' etc. So you will have to hookup a device to test your realtime configuration.