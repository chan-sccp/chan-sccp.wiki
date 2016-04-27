To enable support for the G722 codec on Jave phones, update the SEP...cnf.xml or XMLDefault.cnf.xml files, like this:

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
~~~~