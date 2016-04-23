Dynamic Speeddials
==================

Dynamic SpeedDials give additional information about the status of the lines assigned the speeddial. The Icon displayed changes to indicate "IDLE", "DND", "IN USE" and "RINGING". In the latest version this feature is enabled by default.

To use Normal SpeedDials(old behaviour) instead of Dynamic SpeedDials, you need to use a configure parameter during compilation:

    ./configure --disable-speeddial

–disable-dynamic-speeddial = Do not use any dynamic speeddial 
–disable-dynamic-speeddial-cid = Suppress callerid (still uses dynamic speeddial)