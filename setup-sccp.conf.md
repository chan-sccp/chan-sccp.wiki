Setup chan-sccp-b
=================

Pointers:

 * check ./conf/sccp.conf.*
 * gen_sccpconf
 * describe a minimal sccp.conf
 * describe how to test the initial installation
 * describe how templated configuration files work
 * describe how to include configuration files
 * refer to [Realtime Configuration]
 * refer to [Button Configuration]

Example sccp.conf:
[sccp.conf](../blob/master/conf/sccp.conf)

[[include repo=chan-sccp-b:code path=/trunk/conf/sccp.conf]]

All Possible sccp.conf parameters:
[[include repo=chan-sccp-b:code path=/trunk/conf/sccp.conf.annotated]]

Where are these parameters/options defined:
[[include repo=chan-sccp-b:code path=/trunk/src/sccp_config_entries.hh]]


