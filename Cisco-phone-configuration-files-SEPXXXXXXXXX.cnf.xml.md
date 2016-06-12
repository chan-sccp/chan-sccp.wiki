When configuring phones for use with Cisco Call Manager, the CUCM creates XML-based configuration files which will be pulled by the phone via TFTP or HTTP (depending on model and firmware version).

These XML-files can be created manually to configure the phone for use in asterisk using the chan-sccp module

The commonly known and used configuration options for Java-based phones are explained here. Please note that not all explained functions currently work with asterisk or chan-sccp:

~~~~~~
<?xml version="1.0" encoding="UTF-8"?>
<device xsi:type="axl:XIPPhone" ctiid="6000">
  <fullConfig>true</fullConfig>
  <deviceProtocol>SCCP</deviceProtocol>
~~~~~~
This phone is using a XML configuration encoded in UTF-8. The device type is a IP-Phone, ctiid is optional an can be an extension number. The device Protocol we use is SCCP (instead of SIP).
~~~~~~
<sshUserId>cisco</sshUserId>
<sshPassword>cisco</sshPassword>
~~~~~~
To use a SSH-connection via terminal, this is the login to access the phone. After logging in, another user/password combination is asked. The following can be used:
- log/log:  Realtime-Logging terminal on the phone
- debug/debug: type 'help' for commands after login
- default/user:  normal user shell

Please remind that SSH access has to be enabled to use this feature (see vendor config below)
~~~~~~
<ipAddressMode>2</ipAddressMode>
<allowAutoConfig>true</allowAutoConfig> 
<ipPreferenceModeControl>0</ipPreferenceModeControl>
~~~~~~
The `ipAddressMode` is used to control which IP-version is used on the phone:
- 0: IPV4 only
- 1: IPV6 only
- 2: Both IPV4 and IPV6 enabled

`allowAutoConfig` enables the phone to auto-configure its adress on IPV6 (true or false).  
`ipPreferenceModelControl` is used to select the preferred IP-Version for signaling:
- 0: IPV4
- 1: IPV6
~~~~~~
<tzdata>
<tzolsonversion>2015b</tzolsonversion>
<tzupdater>tzupdater.jar</tzupdater>
</tzdata>
~~~~~~
The built-in time zone configuration on the phone can be updated by using the TZ-Updater files provided by Java. This is optional and the tzupdater.jar has to be present in the TFTP directory.
~~~~~~
<devicePool>
 <dateTimeSetting>
  <dateTemplate>D.M.Y</dateTemplate>
  <timeZone>W. Europe Standard/Daylight Time</timeZone>
  <olsonTimeZone>Europe/Amsterdam</olsonTimeZone>
 <ntps> 
  <ntp>
   <name>X.X.X.X</name>
   <ntpMode>Unicast</ntpMode> 
  </ntp>
 </ntps>
 </dateTimeSetting>
~~~~~~
The `devicePool` section starts with the date and time configuration.  
`dateTemplate` is used to configure how the date and time is displayed (delimiters can be . - or /). D and M fields can be swapped:
- D/M/Y: 2 digit year, 24 hour time format
- D/M/YA: 2 digit year, 12 hour time format
- D/M/YY: 4 digit year, 24 hour time format
- D/M/YYA: 4 digit year, 12 hour time format

`timeZone` describes the time zone the phone works in. The entry has to be exact one of the following entries in the Timezone table field:

Timezone | Minute offset | Timezone | Minute offset
--- | --- | --- | ---
Dateline Standard Time | -720 | Samoa Standard Time | -660 
Hawaiian Standard Time | -600 | Alaskan Standard/Daylight Time | -540
Pacific Standard/Daylight Time | -480 |	Mountain Standard/Daylight Time	| -420
US Mountain Standard Time | -420 | Central Standard/Daylight Time | -360
Mexico Standard/Daylight Time | -360 | Canada Central Standard Time | -360
SA Pacific Standard Time | -300 | Eastern Standard/Daylight Time | -300
US Eastern Standard Time | -300	| Atlantic Standard/Daylight Time | -240
SA Western Standard Time | -240 | Newfoundland Standard/Daylight Time | -210
South America Standard/Daylight Time | -180 | SA Eastern Standard Time | -180
Mid-Atlantic Standard/Daylight Time | -120 | Azores Standard/Daylight Time | -60	
GMT Standard/Daylight Time | +0 | Greenwich Standard Time | +0	
W. Europe Standard/Daylight Time | +60 | GTB Standard/Daylight Time | +60
Egypt Standard/Daylight Time | +60 | E. Europe Standard/Daylight Time | +60
Romance Standard/Daylight Time | +120 | Central Europe Standard/Daylight Time | +120
South Africa Standard Time | +120 | Jerusalem Standard/Daylight Time | +120
Saudi Arabia Standard Time | +180 | Russian Standard/Daylight Time | +180
Iran Standard/Daylight Time | +210 | Caucasus Standard/Daylight Time | +240
Arabian Standard Time | +240 | Afghanistan Standard Time | +270
West Asia Standard Time | +300 | Ekaterinburg Standard Time | +300
India Standard Time | +330 | Central Asia Standard Time | +360
SE Asia Standard Time | +420 | China Standard/Daylight Time | +480
Taipei Standard Time | +480 | Tokyo Standard Time | +540
Cen. Australia Standard/Daylight Time | +570 | AUS Central Standard Time | +570
E. Australia Standard Time | +600 | AUS Eastern Standard/Daylight Time | +600
West Pacific Standard Time | +600 | Tasmania Standard/Daylight Time | +600
Central Pacific Standard Time | +660 | Fiji Standard Time | +720
New Zealand Standard/Daylight Time | +720 | |

- `<olsonTimeZone>`: used if the tzupdater.jar file was configured (see above). The time zone names can be reviewed on Wikipedia (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
- `<ntps>`: one or more NTP-servers are added under each `ntp` section. name is either an IP address or domain name. `ntpMode` should be Unicast.

~~~~~~
<callManagerGroup>
      <members>
        <member priority="0">
          <callManager>
            <name>KP-netdesign</name>
            <description>KP-netdesign PBX</description>
            <ports>
              <ethernetPhonePort>2000</ethernetPhonePort>
            </ports>
            <processNodeName>X.X.X.X</processNodeName>
          </callManager>
        </member>
      </members>
     </callManagerGroup>
<revertPriority>0</revertPriority>
<connectionMonitorDuration>120</connectionMonitorDuration>
~~~~~~
The `callManagerGroup` section is used to tell the phone where Asterisk can be found to register itself. Up to 5 member entries are possible, at least one is needed.
- `member priority="0"`: can be 0-4, lower priorities are tried first.
- `name`: is shown in the status bar when the phone connects to the server.
- `ethernetPhonePort`: connection port to Asterisk (usually Port 2000). 
- `processNodeName`: ip-address or hostname of the Asterisk machine.
- `connectionMonitorDuration`: time in seconds before a phone will try to re-register with a previously failed member that has failed. Used to prevent connections to unreliable members with a lower priority.
~~~~~~
<MissedCallLoggingOption>110</MissedCallLoggingOption>
<commonProfile>
 <phonePassword>cisco</phonePassword>
 <backgroundImageAccess>true</backgroundImageAccess>
 <callLogBlfEnabled>3</callLogBlfEnabled>
</commonProfile>
<loadInformation>SCCP45.9-4-2SR1-1S</loadInformation>
~~~~~~
- `MissedCallLogginOption`: indicating which lines should log missed calls. Contains a string of 0 or 1 for each line (in this example line button 1 and line button 2 log missed calls while line 3 does not log any calls)
- `phonePassword`: if set, the phone ask for this password when unlocking settings in the phones menu by using \#\#\* .  
- `backgroundImageAcess`: true or false, allows the user to change the background image on the phone menu.  
- `callLogBlfEnabled`: used to show the extension state in the Missed, Received and Placed Calls phone entry. It is enabled on *3*. This feature is currently not supported on chan-sccp-b.
- `loadInformation`: contains the firmware load for the phone (without .loads)

~~~~~~
<vendorConfig>
  <ehookEnable>1</ehookEnable>
  <disableSpeaker>false</disableSpeaker>
  <disableSpeakerAndHeadset>false</disableSpeakerAndHeadset>
  <forwardingDelay>1</forwardingDelay>
  <pcPort>0</pcPort>
  <settingsAccess>1</settingsAccess>
  <garp>1</garp>
  <voiceVlanAccess>0</voiceVlanAccess>
  <videoCapability>0</videoCapability>
  <autoSelectLineEnable>1</autoSelectLineEnable>
  <autoCallSelect>1</autoCallSelect>
  <webAccess>0</webAccess>
  <sshAccess>0</sshAccess>
~~~~~~
- `ehookEnable`: Allows the headset to take the phone off-hook (with appropriate hardware) - 1=enabled / 0=disabled
- `disableSpeaker`: Disable Speaker on the phone (not affecting the handset) - true=disabled / false=enabled(default)
- `disableSpeakerAndHeadset`: Disable Speaker and Headset on the phone - true=disabled / false = enabled
- `forwardingDelay`: Delay on forwarding packet information to the switch port - 1=disabled / 0=enabled
- `pcPort`: Activate ethernet switch port on the phone to allow PC connection through the phone - 0=enabled / 1=disabled
- `settingsAccess`: Phone settings can be modified by the user - 0=disabled / 1=enabled(default) / 2=only background/audio
- `garp`: Enables and disables IP phone response to gratuitous Address Resolution Protocol (ARP) messages from the IP phone's Ethernet interface - 0=enabled / 1=disabled
- `voiceVlanAccess`: Voice VLAN access on the switch port of the phone - 0=enabled(default) / 1=disabled
- `videoCapability`: Set Video availability, this should only be set when video is available - 0=no / 1=yes
- `autoSelectLineEnable`: When enabled and being on a call the toast message box will pop-up on receiving a new call (on any line). When disabled, a new call will only be presented in the status line of the phone - 0=disabled / 1=enabled
- `autoCallSelect`: focus of the display returns to active call when there is no interaction for 10 sec. - 0=disabled / 1=enabled
- `webAccess`: Enable web interface of the phone - 0=enabled / 1=disabled / 2=read-only
- `sshAccess`: Enable ssh access to the phone - 0=enabled / 1=disabled(default) 

Some of the following options are used to control the power-save features on the phone. These options can be used on any phone, but not all phones will use them (e.g. phones with monochrome display like 7941 will not deactivate display):
~~~~~~
<daysDisplayNotActive>2,3,4,5,6</daysDisplayNotActive>
<displayOnTime>09:00</displayOnTime>
<displayOnDuration>12:00</displayOnDuration>
<displayIdleTimeout>00:10</displayIdleTimeout>
<spanToPCPort>1</spanToPCPort>
<loggingDisplay>1</loggingDisplay>
<loadServer></loadServer>
<recordingTone>0</recordingTone>
<recordingToneLocalVolume>100</recordingToneLocalVolume>
<recordingToneRemoteVolume>50</recordingToneRemoteVolume>
<recordingToneDuration>1500</recordingToneDuration>
<displayOnWhenIncomingCall>1</displayOnWhenIncomingCall>
<enableAudibleAlert>true</enableAudibleAlert>
<rtcp>0</rtcp>
<moreKeyReversionTimer>5</moreKeyReversionTimer>
<logServer></logServer>	 
~~~~~~
- `daysDisplayNotActive`: Number of days on which the display is not active, Saturday is 1
- `displayOnTime`: Time to activate the display
- `displayOnDuration`: the display is on for hours:minutes
- `displayIdleTimeout`: the display is turned off in hours:minutes without activity
- `spanToPCPort`: Debug information is forwarded to PC port - 0=enabled / 1=disabled
- `loggingDisplay`: logs are shown (also on PC port) - 0=disabled / 1=PC-controlled / 2=enabled
- `loadServer`: Indicates that the phone will use an alternative server to obtain firmware loads and upgrades, rather than the defined TFTP server. This option enables you to indicate a local server to be used for firmware upgrades, which can assist in reducing install times, particularly for upgrades over a WAN.  Enter the hostname or the IP address (using standard IP addressing format) of the server. The indicated server must be running TFTP services and have the load file in the TFTP path. If the load file is not found, the load will not install. The phone will not be redirected to the TFTP server. If this field is left blank, the phone will use the designated TFTP server to obtain its load files and upgrades
- `recordingTone`: Plays a beep when call is being recorded (unfortunately leads to continuous beeps on any call in asterisk) - 0=disabled / 1=enabled
- `recordingToneLocalVolume`: Local volume of recording beep
- `recordingToneRemoteVolume`: Remote volume of recording beep
- `recordingToneDuration`: Length in milliseconds of recording beep
- `displayOnWhenIncomingCall`: Display is activated upon incoming call - 0=disabled / 1=enabled   
- `enableAudibleAlert`: Plays a beep 10 minutes before phone shutdown (when using PowerSave Plus) - true or false
- `moreKeyReversionTimer`: Time in seconds after the display returns from "more" key options
- `logServer`: Specifies a log server by IP or domain name  

~~~~~~
 <g722CodecSupport>2</g722CodecSupport>
 <headsetWidebandUIControl>0</headsetWidebandUIControl>
 <handsetWidebandUIControl>0</handsetWidebandUIControl> 
 <headsetWidebandEnable>0</headsetWidebandEnable> 
 <handsetWidebandEnable>0</handsetWidebandEnable>
 <peerFirmwareSharing>1</peerFirmwareSharing>
 <enableCdpSwPort>1</enableCdpSwPort>
 <enableCdpPcPort>1</enableCdpPcPort>
 <enableLldpSwPort>1</enableLldpSwPort>
 <enableLldpPcPort>1</enableLldpPcPort>
 <lldpAssetId></lldpAssetId>
 <powerPriority>1</powerPriority>
 <ipv6LogServer></ipv6LogServer>
 <detectCMConnectionFailure>0</detectCMConnectionFailure>
 <minimumRingVolume>0</minimumRingVolume>
 <sideToneLevel>0</sideToneLevel>
 <useEnblocDialing>1</useEnblocDialing>
 <handsetHeadsetMonitor>1</handsetHeadsetMonitor>
 <headsetRecording>1</headsetRecording>
</vendorConfig>
~~~~~~
- `g722CodecSupport`: G722 Codec Availability - 0=default / 1=disabled / 2=enabled (see also `advertiseG722Codec` below)
- `headsetWidebandUIControl`: Enables or disables wideband headset option on supported IP phones. If the headsetWidebandUIControl parameter is set to Enable (0), the option set in the phone UI has priority over the value set for this parameter. - 0=enabled / 1=disabled
- `handsetWidebandUIControl`: Wideband Handset Control on the phone - 0 enabled / 1
- `headsetWidebandEnable`: Wideband Headset Option - 0=enabled / 1=disabled
- `handsetWidebandEnable`: Wideband Handset Option - 0=default / 1=enabled / 2=disabled
- `peerFirmwareSharing`: not commonly used option to deploy firmware from phone to phone - 0=disabled / 1=enabled
- `minimumRingVolume`: Lowest allowed ring volume - 0=silent
- `sideToneLevel`: headset volume level - 0=normal / 1=high / 2=low / 4=off
- `useEnblocDialing`: SCCP-standard behaviour, but anyways - 1=enabled
- `handsetHeadsetMonitor`: the inactive handset/headset can be deactivated - 0=the not used handset/headset on a call is deactivated / 1=both handset/headset can be used simultaniously on a call
- `headsetRecording`: Both handset and headset will be merged on a call recording if enabled - 1=enabled / 0=disabled  

When using sidecar expansion modules, the following lines have to be added to use the sidecar:
~~~~~~
<addOnModules>
 <addOnModule idx="1">
  <deviceType>7916</deviceType>
  <deviceLine>24</deviceLine>
  <loadInformation>B016-1-0-4-2</loadInformation>
 </addOnModule>
</addOnModules>
~~~~~~
- `deviceType`: Cisco Expansion module name (e.g. 7914 or 7916)
- `deviceLine`: number of line buttons
- `loadInformation`: file name of the firmware load  

User and network locale information follow. The version number entries are solely used for information purposes on the phone.
~~~~~~
<userLocale>
 <name>German_Germany</name>
 <uid>3</uid>
 <langCode>de_DE</langCode>
 <version>11.0(2.9902)</version>
 <winCharSet>iso-8859-1</winCharSet>
</userLocale>
<networkLocale>Germany</networkLocale>
 <networkLocaleInfo>
 <name>Germany</name>
 <version>11.0(2.9902)</version>
</networkLocaleInfo>
~~~~~
The phones will pick-up the language files from the respective directory (German_Germany in this example) on the TFTP server. The directory name is case-sensitive depending on the various Cisco Firmwares.
~~~~~~
<deviceSecurityMode>0</deviceSecurityMode>
<idleTimeout>0</idleTimeout>
<authenticationURL>http://x.x.x.x/ciscoauth.php</authenticationURL>
<directoryURL></directoryURL>
<idleURL></idleURL>
<informationURL></informationURL>
<messagesURL></messagesURL>
<proxyServerURL></proxyServerURL>
<servicesURL>http://x.x.x.x/service_start.php</servicesURL>
<secureAuthenticationURL></secureAuthenticationURL>
<secureDirectoryURL></secureDirectoryURL>
<secureIdleURL></secureIdleURL>
<secureInformationURL></secureInformationURL>
<secureMessagesURL></secureMessagesURL>
<secureServicesURL></secureServicesURL>
<dscpForSCCPPhoneConfig>104</dscpForSCCPPhoneConfig>
<dscpForSCCPPhoneServices>0</dscpForSCCPPhoneServices>
<dscpForCm2Dvce>184</dscpForCm2Dvce>
<transportLayerProtocol>4</transportLayerProtocol>
<dndCallAlert>5</dndCallAlert>
<dndReminderTimer>60</dndReminderTimer>
<phonePersonalization>1</phonePersonalization>
<rollover>0</rollover>
<singleButtonBarge>1</singleButtonBarge>
<joinAcrossLines>1</joinAcrossLines>
<autoCallPickupEnable>false</autoCallPickupEnable>
<blfAudibleAlertSettingOfIdleStation>1</blfAudibleAlertSettingOfIdleStation>
<blfAudibleAlertSettingOfBusyStation>1</blfAudibleAlertSettingOfBusyStation>
<capfAuthMode>0</capfAuthMode> 
<capfList>
 <capf>
  <phonePort></phonePort>
  <processNodeName></processNodeName>
 </capf>
</capfList>
<certHash></certHash>
<encrConfig>false</encrConfig>
<advertiseG722Codec>1</advertiseG722Codec>
<userId></userId>
 <phoneServices>
  	<provisioning>0</provisioning>
	<phoneService  type="1" category="0">
		<name>Missed Calls</name>
		<url>Application:Cisco/MissedCalls</url>
		<vendor></vendor>
		<version></version>
	</phoneService>
	<phoneService  type="2" category="0">
		<name>Voicemail</name>
		<url>Application:Cisco/Voicemail</url>
		<vendor></vendor>
		<version></version>
	</phoneService>
	<phoneService  type="1" category="0">
		<name>Received Calls</name>
		<url>Application:Cisco/ReceivedCalls</url>
		<vendor></vendor>
		<version></version>
	</phoneService>
	<phoneService  type="1" category="0">
		<name>Placed Calls</name>
		<url>Application:Cisco/PlacedCalls</url>
		<vendor></vendor>
		<version></version>
	</phoneService>
    <phoneService  type="1" category="0">
		<name>Personal Directory</name>
		<url>Application:Cisco/PersonalDirectory</url>
		<vendor></vendor>
		<version></version>
	 </phoneService>
 	 <phoneService  type="1" category="0">
		<name>Corporate Directory</name>
		<url>Application:Cisco/CorporateDirectory</url>
		<vendor></vendor>
		<version></version>
	 </phoneService>
   </phoneServices>
</device>
~~~~~~
The URL options for directory, services, etc. can be used to link XML- or PHP-based services. An alternate approach is to use the <phoneService> section to provide the function for the various phone buttons.  
- `authenticationURL`: when using some tweaks like Screenshots, the phone looks for a file to authenticate the user. This file should provide the information echo "AUTHORIZED"
- `transportLayerProtocol`: Connection protocol - 4=TCP or UDP (default, depending on phone) / 2=UDP / 1=TCP
- `dndCallAlert`: how the phone displays an incoming call when DND is enabled - 1=Disable / 2=Flash Only / 5=Beep Only
- `dndReminderTimer`: Beep on every x minutes when DND is active
- `phonePersonalization`: enable chan-sccp to send XML to the phone to set ring tone or background - 1=enabled / 0=disabled
- `autoCallPickupEnable`: call is directly picked-up when pressing Pick-Up (only on Cisco) - true or false
- `blfAudibleAlertSettingOfIdleStation`: play a beep tone when extension monitored by a BLF line key becomes idle - 1=enabled / 0=disabled
- `blfAudibleAlertSettingOfBusyStation`: play a beep tone when extension monitored by a BLF line key becomes idle - 1=enabled / 0=disabled
- `advertiseG722Codec`: G722 Codec Availability - 1=enabled / 0=disabled
- `phoneServices` - `provisioning`: configure the phone to use the phoneServices or the .....URL parameters or both - 0:	Use \<phoneServices/\> only / 1:Use \<servicesURL/>, \<directoryURL/> and \<messagesURL/> only / 2 Use both
- `phoneService type`: type = 0 -> applicaton menu / type = 1 -> contacts menu / type = 2 -> messages menu