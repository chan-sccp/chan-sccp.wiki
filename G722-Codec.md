To enable support for the G722 codec on Java phones, update the SEP...cnf.xml or XMLDefault.cnf.xml files, like this:

~~~~~
<?xml version="1.0" encoding="UTF-8"?>
<device>
  ...
  <vendorConfig>
    ...
    <g722CodecSupport>2</g722CodecSupport>  <!-- 0 = get from enterprise config, 1 = Disabled. 2 = Forced Enabled. -->
    ...
  </vendorConfig>
  <advertiseG722Codec>1</advertiseG722Codec>
  ...
</device>
~~~~~

In addition put the following in the General section of the SCCP.conf file so the codecs are used:
~~~~~
disallow=all
allow=g722
allow=alaw
allow=ulaw
allow=g729
~~~~~
Putting g722 first means it will try g722 first then work down through the list.  This allows you to make SCCP to SIP calls using g722 as the default codec.