Since V4.1 we have added automatic NAT Detection which is the new default status. 

    nat=auto                             # you can leave this out, because it is the default value.

Only if you need to 'force' NAT for a particular device, you can set:

    nat=yes

Example:

    [general]
    ...
    deny = 0.0.0.0/255.255.255.0
    permit = 10.10.10.0/255.255.255.0
    localnet = 10.10.10.0/255.255.255.0
    externip = 1.2.3.4
    nat = auto                              # you can leave this out, it is the default.

    [SEP000000112222]
    ...
    deny = 0.0.0.0/255.255.255.0
    permit = 10.10.10.0/255.255.255.0
    
    [SEP001122334455]
    ...
    deny = 0.0.0.0/255.255.255.0
    permit = 172.20.0.0/255.255.255.0
    
    [SEP002233445566]
    ...
    deny = 0.0.0.0/255.255.255.0
    permit = 172.20.0.0/255.255.255.0
    nat = yes                              # Force NAT to 'on', only do this when absolutely necessary.

Device SEP001122334455 and SEP002233445566 are in a remote office and are connected over NAT. SEP001122334455 uses automatic NAT detection (which is the default) once it registers it's nat status will be 'nat = yes (auto)'. SEP000000112222 is an internal HQ device (nat = auto, will result in 'nat=No (auto)' after registering.

More:
--------
* [[Trouble using VOIP and SCCP through a Firewall (NAT)]]
* [[DirectRTP]]