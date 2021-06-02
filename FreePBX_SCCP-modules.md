FreePBX Plugin Modules:
-----

There have been multiple FreePBX Plugin module over time. The current one is [Chan_SCCP GUI Manager for FreePBX](https://github.com/chan-sccp/sccp_manager) also called 'sccp_manager'. 

chan-sccp/sccp_manager is a fork of phantomVl/SCCP_Manager maintained by @phantomVl ([See below](FreePBX_SCCP-modules#historic-plugin-modules)).
phantomVl/sccp_manager is a fork of cynjut/SCCP_Manager created by @cynjut ([See below](FreePBX_SCCP-modules#historic-plugin-modules)).

Prerequisites
----

sccp_manager requires PHPx.x-zip to be installed (where x.x is the installed version of PHP).
For example, on Debian, using PHP7.3
```
apt-get install PHP7.3-zip
```

How to install sccp_manager
-----

1. Creating mysql DB from source using
```
mysql -p asterisk < /usr/src/chan-sccp/conf/mysql-v5_enum.sql
```
2. Create a new tab and log in to FreePBX
3. Go to Admin -> Module Admin
4. Click Upload Modules.
5. Enter one of the following urls:

Stable
```
https://github.com/chan-sccp/sccp_manager/tarball/develop/chan-sccp-sccp_manager-legacy-1-g9ef59f0.tar
```
Develop. _This module can be updated through module admin as modifications are made, but may still have issues_
```
https://github.com/chan-sccp/sccp_manager/archive/refs/heads/develop.zip
```
6. Click Download From Web.
7. Click Manage Local Modules.
8. Find and click SCCP Manager. Check Install. Click Process button.
9. Confirm installation.
10. Close Status window.
11. Apply Config to FreePBX.
12. Continue to [[Using-SCCP_Manager-to-Manage-chan-sccp]]

Historic Plugin Modules
-----
These are third-party modules, so please contact their developer if you have any questions/issues. They might need your help to update / fix and maintain, give them a shout.

Obsolete/Old Plugin Modules.
* [SCCP_Manager](https://github.com/Cynjut/SCCP_Manager) (Deprecated / Unmaintained)
* [chan-sccp-b-freepbx-module](https://github.com/dbdave/chan-sccp-b-freepbx-module) (Deprecated / Unmaintained)
