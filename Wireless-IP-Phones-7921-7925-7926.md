# Wireless IP Phones 7921/7925/7926

## Wireless Configuration
To configure the wireless network, you can press `**#` in the wireless settings menu to unlock the menu.
When using a WPA2-PSK network, make sure to select _Auto (AKM)_ as the security mode.

## Potential problems
If you're getting messages in your log similar to:

```
SCCP: Alarm Message: Severity: Informational (2), Name=SEPXXXXXXXXXXXX Load=CP7925G-1.4.8.4 Last=TCP-Timeout [67584/1241711370]
sccp_session.c:679 sccp_session_device_thread: SEPXXXXXXXXXXXX: Closing session because connection timed out after 98 seconds (ip-address: SEPXXXXXXXXXXXX).
```
try to disable WMM Mode (Wi-Fi Multimedia) in your Wireless Router/Access Point.

If you messed anything up you can reset the phone to factory default settings. To do this, go to _Settings → Phone settings_ and press `**2` - Confirm your action using the softkeys.

## Additional XML configuration options

```
<WlanProfile1>0</WlanProfile1>
<WlanProfile2>0</WlanProfile1>
<WlanProfile3>0</WlanProfile1>
<WlanProfile4>0</WlanProfile1>
<specialNumbers></specialNumbers>
<PushToTalkURL></PushToTalkURL>
<unlockSettingsSequence></unlockSettingsSequence>
<outOfRangeAlert></outOfRangeAlert>
<scanningMode></scanningMode>
<powerOffWhenCharging></powerOffWhenCharging>
<barCodeSymbologyGroup></barCodeSymbologyGroup>
<scannerCommands></scannerCommands>
```

## Links
Deployment: [https://www.cisco.com/c/dam/en/us/td/docs/voice_ip_comm/cuipph/7925g/7_0/english/deployment/guide/7925dply.pdf](https://www.cisco.com/c/dam/en/us/td/docs/voice_ip_comm/cuipph/7925g/7_0/english/deployment/guide/7925dply.pdf)