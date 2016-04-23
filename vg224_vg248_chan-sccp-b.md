Cisco Analog Gateways Devices and Chan-sccp-b
=============================================

While configuring cisco vg224 and cisco vg248 with chan-sccp, you will need addresses of the phone lines. 
Cisco VG224 consist of 24 phone lines and VG248 consists of 48 phone lines. 
 
Cisco VG224
-----------
First 13 characters are mac address of the device and the others are the phone line addresses. 
These line addresses starting from 00 and after 17(line 17) it continues with 0A,0B.... 
 
For example on a VG224 they might look like:

    Phone line 1      ANXXXXXXXXXXX00 
    Phone line 2      ANXXXXXXXXXXX01 
    Phone line 3      ANXXXXXXXXXXX02 
    Phone line 4      ANXXXXXXXXXXX03 
    Phone line 5      ANXXXXXXXXXXX04 
    Phone line 6      ANXXXXXXXXXXX05 
    Phone line 7      ANXXXXXXXXXXX06 
    Phone line 8      ANXXXXXXXXXXX07 
    Phone line 9      ANXXXXXXXXXXX08 
    Phone line 10     ANXXXXXXXXXXX09 
    Phone line 11     ANXXXXXXXXXXX10 
    Phone line 12     ANXXXXXXXXXXX11 
    Phone line 13     ANXXXXXXXXXXX12 
    Phone line 14     ANXXXXXXXXXXX13 
    Phone line 15     ANXXXXXXXXXXX14 
    Phone line 16     ANXXXXXXXXXXX15 
    Phone line 17     ANXXXXXXXXXXX16 
    Phone line 18     ANXXXXXXXXXXX17 
    Phone line 19     ANXXXXXXXXXXX0A 
    Phone line 20     ANXXXXXXXXXXX0B 
    Phone line 21     ANXXXXXXXXXXX0C 
    Phone line 22     ANXXXXXXXXXXX0D 
    Phone line 23     ANXXXXXXXXXXX0E 
    Phone line 24     ANXXXXXXXXXXX0F 
 
Cisco VG248
-----------
Again first 13 characters are mac address of the device and the others are the phone line addresses. 
These line addresses starting from 01 and ends with 48. 
 
For example on a VG224 they might look like:

    Phone line 1 VGXXXXXXXXXXX01 
    Phone line 2 VGXXXXXXXXXXX02 
    Phone line 3 VGXXXXXXXXXXX03 
    Phone line 4 VGXXXXXXXXXXX04 
    Phone line 5 VGXXXXXXXXXXX05 
    Phone line 6 VGXXXXXXXXXXX06 
    Phone line 7 VGXXXXXXXXXXX07 
    Phone line 8 VGXXXXXXXXXXX08 
    Phone line 9 VGXXXXXXXXXXX09 
    Phone line 10 VGXXXXXXXXXXX10 
    Phone line 11 VGXXXXXXXXXXX11 
    Phone line 12 VGXXXXXXXXXXX12 
    Phone line 13 VGXXXXXXXXXXX13 
    Phone line 14 VGXXXXXXXXXXX14 
    Phone line 15 VGXXXXXXXXXXX15 
    Phone line 16 VGXXXXXXXXXXX16 
    Phone line 17 VGXXXXXXXXXXX17 
    Phone line 18 VGXXXXXXXXXXX18 
    Phone line 19 VGXXXXXXXXXXX19 
    Phone line 20 VGXXXXXXXXXXX20 
    Phone line 21 VGXXXXXXXXXXX21 
    Phone line 22 VGXXXXXXXXXXX22 
    Phone line 23 VGXXXXXXXXXXX23 
    Phone line 24 VGXXXXXXXXXXX24 
    Phone line 25 VGXXXXXXXXXXX25 
    Phone line 26 VGXXXXXXXXXXX26 
    Phone line 27 VGXXXXXXXXXXX27 
    Phone line 28 VGXXXXXXXXXXX28 
    Phone line 29 VGXXXXXXXXXXX29 
    Phone line 30 VGXXXXXXXXXXX30 
    Phone line 31 VGXXXXXXXXXXX31 
    Phone line 32 VGXXXXXXXXXXX32 
    Phone line 33 VGXXXXXXXXXXX33 
    Phone line 34 VGXXXXXXXXXXX34 
    Phone line 35 VGXXXXXXXXXXX35 
    Phone line 36 VGXXXXXXXXXXX36 
    Phone line 37 VGXXXXXXXXXXX37 
    Phone line 38 VGXXXXXXXXXXX38 
    Phone line 39 VGXXXXXXXXXXX39 
    Phone line 40 VGXXXXXXXXXXX40 
    Phone line 41 VGXXXXXXXXXXX41 
    Phone line 42 VGXXXXXXXXXXX42 
    Phone line 43 VGXXXXXXXXXXX43 
    Phone line 44 VGXXXXXXXXXXX44 
    Phone line 45 VGXXXXXXXXXXX45 
    Phone line 46 VGXXXXXXXXXXX46 
    Phone line 47 VGXXXXXXXXXXX47 
    Phone line 48 VGXXXXXXXXXXX48 
 
To use these 'devices' with chan-sccp-b, you can use this in your sccp.conf file
(Please update the file according to the version/revision of chan-sccp-b you are using):

    [general] 
    servername = server name 
    keepalive = 60 
    debug = core,config 
    dateformat = D.M.Y 
     
    ; ip-address 
    bindaddr = 0.0.0.0 
    port = 2000 
    deny = 0.0.0.0/0.0.0.0 
    permit = 192.168.0.0/255.255.0.0 
    externip = 192.168.0.2 
    nat = off 
     
    ; codecs 
    disallow = all 
    allow = ulaw 
    allow = alaw 
    allow = g711 
    allow = g711a 
    allow = g711u 
    allow = g729 
     
    ;digit timeout 
    firstdigittimeout = 16 
    digittimeout = 2 
    autoanswer_ring_time = 1 
    autoanswer_tone = 0x32 
    remotehangup_tone = 0x32 
    transfer_tone = 0 
    transfer_on_hangup = off 
    callwaiting_tone = 0x2d 
     
    ; general context (incoming / outgoing) 
    context = from-internal ; freepbx specific 
    musicclass = default 
    language = en  
    ;qos 
    sccp_tos = 0x68 
    sccp_cos = 4 
    audio_tos = 0xB8 
    audio_cos = 6 
    video_tos = 0x88 
    video_cos = 5 
     
    ; features 
    private = on 
    callanswerorder = oldestfirst 
    directed_pickup_modeanswer = on 
     
    ; sound quality 
    echocancel = on 
    silencesuppression = off 
     
    ; hotline 
    hotline_enabled = no 
    hotline_context = default 
    hotline_extension = 111 
     
    ;for each phone line you need to add line address. 
    [VGXXXXXXXXXXX01]  
    description = VG248 - 1 
    addon = VG248 
    devicetype = VG248 
    park = off 
    button = speeddial,Helpdesk, 98112, 98112@hints  ; Add SpeedDial to Helpdesk 
    button = line, 2688,default ; Assign Line 98011 to Device and use this as default line 
    button = speeddial,Phone 2 Line 1, 98021, 98021@hints ; Add SpeedDial to Phone Number Two Line 1 
    cfwdall = off 
    type = device 
    keepalive = 60 
    ;tzoffset = +2 
    transfer = on 
    park = on 
    cfwdall = off 
    cfwdbusy = off 
    cfwdnoanswer = off 
    directed_pickup = on 
    directed_pickup_context = default 
    directed_pickup_modeanswer = on 
    dtmfmode = inband 
    ;imageversion = P00405000700 
    deny=0.0.0.0/0.0.0.0 
    permit=192.168.0.2/255.255.255.0 
    dndFeature = on 
    nat=off 
    directrtp=off 
    earlyrtp = progress 
    private = on 
    mwilamp = on 
    mwioncall = off 
    setvar=testvar=value 
    cfwdall = on 
     
    [2688] ; phone number 
    id = 2688 
    type = line 
    pin = 1234 
    label = 2688 
    description = Line 2688 
    mailbox = 10011 
    cid_name = MY CID 
    cid_num = 98011 
    accountcode=79011 
    callgroup=1,3-4 
    pickupgroup=1,3-5 
    ;amaflags =  
    context = default 
    incominglimit = 2 
    transfer = on 
    vmnum = 600 
    meetme = on 
    meetmeopts = qxd 
    meetmenum = 700 
    trnsfvm = 1000 
    secondary_dialtone_digits = 9 
    secondary_dialtone_tone = 0x22 
    musicclass=default 
    language=en 
    audio_tos = 0xB8 
    audio_cos = 6 
    video_tos = 0x88 
    video_cos = 5 
    echocancel = on 
    silencesuppression = off 
    setvar=testvar2=my value 
    dnd = on 

    ; .... More Device Entries

    [VGXXXXXXXXXXX048]  
    description = VG248 - 48 
    addon = VG248 
    devicetype = VG248 
    park = off 
    button = speeddial,Helpdesk, 98112, 98112@hints  ; Add SpeedDial to Helpdesk 
    button = line, 2681,default ; Assign Line 98011 to Device and use this as default line 
    button = speeddial,Phone 2 Line 1, 98021, 98021@hints ; Add SpeedDial to Phone Number Two Line 1 
    cfwdall = off 
    type = device 
    keepalive = 60 
    ;tzoffset = +2 
    transfer = on 
    park = on 
    cfwdall = off 
    cfwdbusy = off 
    cfwdnoanswer = off 
    directed_pickup = on 
    directed_pickup_context = default 
    directed_pickup_modeanswer = on 
    dtmfmode = inband 
    ;imageversion = P00405000700 
    deny=0.0.0.0/0.0.0.0 
    permit=192.168.0.2/255.255.255.0 
    dndFeature = on 
    nat=off 
    directrtp=off 
    earlyrtp = progress 
    private = on 
    mwilamp = on 
    mwioncall = off 
    setvar=testvar=value 
    cfwdall = on 
     
    [2681] ; phone number 
    id = 2681 
    type = line 
    pin = 1234 
    label = 2681 
    description = Line 2681 
    mailbox = 10011 
    cid_name = MY CID 
    cid_num = 98011 
    accountcode=79011 
    callgroup=1,3-4 
    pickupgroup=1,3-5 
    ;amaflags =  
    context = default 
    incominglimit = 2 
    transfer = on 
    vmnum = 600 
    meetme = on 
    meetmeopts = qxd 
    meetmenum = 700 
    trnsfvm = 1000 
    secondary_dialtone_digits = 9 
    secondary_dialtone_tone = 0x22 
    musicclass=default 
    language=en 
    audio_tos = 0xB8 
    audio_cos = 6 
    video_tos = 0x88 
    video_cos = 5 
    echocancel = on 
    silencesuppression = off 
    setvar=testvar2=my value 
    dnd = on 
 

For configuration of Cisco  VG224 device might look something like:
[[include ref=vg224_config]]
 
You can use the Web Interface of the VG224/VG248 to change the settings for:

 - Configure>Telephony>CallManager TFTP server : asterisk server ip address 
 - Configure>Telephony>Advanced settings>SRST policy : enabled: use specified provider
 - Configure>Telephony>Advanced settings>SRST provider : asterisk server ip address 

