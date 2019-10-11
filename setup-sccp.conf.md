Setup chan-sccp-b
=================

sccp.conf options explained:
 * Read more about each of the [[sccp.conf options]]
 * Check [[Deprecated - Obsoleted-Parameters]]

Examples & Pointers:
 * check the sccp.conf.* in the [conf-directory](../blob/develop/conf/)
 * Start by using the [sccp.conf.minimal](../raw/develop/conf/sccp.conf.minimal) and build from there, following the comments in [sccp.conf.annotated](../raw/develop/conf/sccp.conf.annotated)
 * test your initial installation
 * checkout how templated configuration files work [here](../blob/develop/conf/sccp_templated.conf)
 * Note that you can also include configuration files to create a hierarchy [see](../blob/develop/conf/sccp.conf.freepbx)
 * checkout [[Realtime Configuration]]
 * make sure you understand [[Button Configuration]]
 * Also try out 'contrib/gen_sccpconf/gen_sccpconf' which can generate an sccp.conf for you

Examples:
- basic [sccp.conf](../raw/develop/conf/sccp.conf)
- minimal [sccp.conf](../raw/develop/conf/sccp.conf.minimal)
- extended [sccp.conf](../raw/develop/conf/sccp.conf.annotated) with all possible parameters

These parameters/options are defined directly in the sources [here](../raw/develop/src/sccp_config_entries.hh)



