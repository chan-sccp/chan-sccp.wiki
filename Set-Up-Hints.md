# Set Up Hints

To Set up Hints for BLF Speeddials you need to do the following:
1. Create the Hint in your Dialplan (In this example we will use [foobar] as our Dialplan Context)
2. Add the Speedial Button to your Device (Either in the Realtime DB or sccp.conf depending on your setup)

## In Your Dialplan Define your hint
In your extensions.conf file you can define your hint with your Extension:
```
[foobar]
exten => 98011,1,Dial(SCCP/98011,45)
same => hint,SCCP/98011
```

## In Your Device Button Settings (sccp.conf) you Define the Speeddial and list the hint
```
[SEP001122334455]
description = Phone Number One
devicetype = 7960
button = line, 98112,default
button = speeddial,Helpdesk, 98011, 98011@foobar
```
Note: In the SpeedDial button we define the hint as 'Extension@DialplanContext'

## In case you are using Realtime DB you would Insert a record into the buttonconfig table, like so:
```
insert into buttonconfig (device,instance,type,name,options) VALUES("SEP001122334455",2,"speeddial","Helpdesk","98011,98011@foobar");
```

Note: In the SpeedDial button definition the hint is referred to using 'Extension@DialplanContext'. 
Note: If your hints and device were to live the same context, you can simply use 'Extension' instead.