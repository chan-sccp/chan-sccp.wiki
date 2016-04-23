setup tftpboot directory
========================

contents of /tftpboot

    DISTINCTIVERINGLIST.XML
    RINGLIST.XML
    Desktops/
    SEP<mac_of_sccp_phone>.cnf.xml
    XMLDefault.cnf.xml
    Latest SCCP Firmware Files

Check these pages about setting up [ringtone](Adding custom ringtones) and [backgrounds](Adding custom background images)

SEP<mac_of_sccp_phone>.cnf.xml
(Look in ./conf/tftp/ for more examples)

Examples:
7960: [conf/tftp/SEP0000000000.cnf.xml](https://sourceforge.net/p/chan-sccp-b/code/HEAD/tree/trunk/conf/tftp/SEP0000000000.cnf.xml_796x_template)
7970: [conf/tftp/SEP0000000000.cnf.xml](https://sourceforge.net/p/chan-sccp-b/code/HEAD/tree/trunk/conf/tftp/SEP0000000000.cnf.xml_797x_template)

XMLDefault.cnf.xml:
[[include repo=chan-sccp-b:code path=/trunk/conf/tftp/XMLDefault.cnf.xml]]

Tip:
To reduce the amount of work when setting up new phone, instead of copying SEP...cnf.xml file, you can just create a small number of template files per type and softlink directly to them (reduce diskspace / work).

You can find more information about the parameters inside the cnf.xml files via [conf/tftp/SEP0000000000.cnf.xml_annotated](https://sourceforge.net/p/chan-sccp-b/code/HEAD/tree/trunk/conf/tftp/SEP0000000000.cnf.xml_annotated)
