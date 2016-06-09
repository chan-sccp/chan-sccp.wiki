The 7916 sidecar has 2 pages of 12 buttons together with a large LCD.
It works with the 7962G, 7965G, and 7975G phones only.  Others can use the monochrome 7915 sidecar. 

### Firmware and XML File config
Download the latest firmware for the side car from the Cisco Website - get the ZIP file version and extract the file to our TFTP directory.   B016-1-0-4.SBN is the latest available vaersion at this time.

I had to add the following to the SEPXXXXXXXX.CFG.XML file to make the phone notice it had the side car connected and also to push it to the latest firmware.

~~~~~
....
<addOnModules>
 <addOnModule idx="1">
  <loadInformation>B016-1-0-4</loadInformation>
 </addOnModule>
</addOnModules>
....
~~~~~
If you have more than 1 side car you can define an additional one with idx="2".

### Adding button definitions to sccp.conf
in sccp.conf you can add blank lines to the phone definition until you use up all the phone slots (6 on the 7965).
I then added the keys I wanted and they appear on the sidecar.
~~~~~
[SEPE80462134E73]
description = Phone Three
devicetype = 7965
addon = 7915
park = on
button = speeddial,Helpdesk, 98010		  		; Add SpeedDial to Helpdesk (without hint)
button = line, 98021
button= feature,Record calls,monitor				;record calls using automon (asterisk >= 1.6 only)
button = speeddial,Phone 1 Line 1, 98011, 98011@ext-local
button = speeddial,Phone 1 Line 2, 98012, 98012@ext-local
button = empty ; THATS the 6th Entry so the next is on the Sidecar
button = speeddial,Phone 1 Line 1, 98011, 98011@ext-local
button = speeddial,Phone 1 Line 2, 98012, 98012@ext-local
button = speeddial,Phone 2 Line 1, 98021, 98021@ext-local
button = empty
button = empty
button = empty
button = empty
button = empty
button = empty
button = empty
button = empty
button= feature,Record calls,monitor				;record calls using automon (asterisk >= 1.6 only)

~~~~~

### Powering the Sidecar
Make sure you use an external Power Supply with the Sidecar as if your phone is PoE powered as PoE can not power the phone AND the sidecar.  You can either connect the PWR-CUBE-3 to the sidecar DC jack, or if you connect it to the socket on the phone it will power both the phone AND the sidecar.