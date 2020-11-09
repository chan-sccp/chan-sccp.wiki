# About Cisco™ 7900 Series Key IDs

![7900 Series Key ID Diagram](http://rsrc.jcis.us/KeyIDs-79xxv2.jpg)

Most of the 7900 series of phones from Cisco™ include a Help key in the middle of the function cluster to the right of the phone. When this key is pressed before another key or pressed alone followed by pausing for 3 seconds, the phone sends an ID variable back to a URL. This URL is defined in your SEP configuration file as:

```<informationURL>http://server-name-or-IP/script.php</informationURL>```

### HTTP URL with variables

When the Help key is pressed alone followed by a pause, the following is sent:

```_GET /applications/info.php?locale=English_United_States&name=SEP1234567890AB&id=4003```

#### Breaking It Down

| URL part | Refers To |
| :-- | :-- |
| /applications/info.php? | The URL defined in your telephone's configuration "SEP-MAC" file for the "Phone information URL" |
| locale=English_United_States | The locale defined in the telephone's "SEP-MAC" file |
| name=SEP1234567890AB | The MAC address of the telephone that sent the key combination. |
| id=4003 | The ID of the key pressed after Help, or the ID of the Help key itself, _4003_, if pressed alone. |

This is a listing of IDs for all of the keys on the 7900 series of telephones to assist you if you decide to script against them to provide for additional functionality. You can display helpful information about a key, function or feature like the Cisco Call Manager platform or use the Help key like a shift or "feature key" to double the functionality of each key on your telephone.

### Examples:

| Key of interest | Regular Function | When shifted with Help, it could... |
| :-- | :-- | :-- |
| "Screen On" Key | Turns the screen on if asleep. (Turns off touch functionality if held down for 60s) | Turn the screen OFF manually. |
| Speed Dial Key | Calls a pre-defined telephone number | Call an alternate telephone number. |
| Speaker Key | Initiates new call, switches current call audio to loudspeaker, or disconnects ongoing loudspeaker call. | Initiate a system-wide page |

As you can see, the possibilities are endless.

A listing of XML commands and functions as well as a description and example for each is available in the Cisco [XML Development Guide](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/8_5_1/xsi_dev_guide/xmlobjects.html#wp1083420), and a listing of service and internal URIs in Cisco's [Phone Services Application Development Notes](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/9-1-1/CUIP_BK_P82B3B16_00_phones-services-application-development-notes/CUIP_BK_P82B3B16_00_phones-services-application-development-notes_chapter_0101.html#CUIP_RF_P990FDC6_00).

***

## 79XX Models without a discreet Help key

| Phone Type | Phone Model Number |
| :-- | :-- |
| Single-line Desk Sets | 7902, 7905, 7910, 7911, 7912 |
| Cordless Wi-Fi Phones | 7920, 7921, 7925, 7926 |
| Reception and Retail | 7931 |
| Conference Phones | 7935, 7936, 7937 |

Some 7900 model phones do not include a discreet Help key, however, there is a "Help" menu item under "Services". (_On models 7920, 7921, 7925 and 7926, pressing the left arrow sends key ID 4021 to the server. There is no "Help" entry in the services menu._) 

While you cannot script against individual keys on these models, you can direct the user to a specific URL when "Help" is selected from the services menu. The ID sent to the web server for the "Help" menu entry is **4021.**

## Line Keys

On the CP-7970G, CP-7971G, and CP-7975G there are a total of 8 lighted line, feature and/or speed dial keys to the right of the screen. The Key/Action ID for these keys _**when used as line keys**_ are:

| Line Key | Key ID |
| :-- | :-- |
|1|8012|
|2|8013|
|3|8014|
|4|8015|
|5|8016|
|6|8017|
|7|8018|
|8|8019|

## Feature Keys

When keys are used for anything other than line or line pool access.
Example: BLF, Speed Dial or Visual Parking Lot.

_Note: The key ID remains the same regardless of the state of the line._

| Feature Key | Key ID |
| :-- | :-- |
|1|8125|
|2|8126|
|3|8127|
|4|8128|
|5|8129|
|6|8130|
|7|8131|
|8|8132|

## Dialing Keypad

| Digit | Key ID |
| :--: | :-- |
| 0 | 8000 |
| 1 | 8001 |
| 2 | 8002 |
| 3 | 8003 |
| 4 | 8004 |
| 5 | 8005 |
| 6 | 8006 |
| 7 | 8007 |
| 8 | 8008 |
| 9 | 8009 |
| # | 8010 |
| * | 8011 |

## Softkeys

| Softkey | Key ID |
| :-- | :-- |
| Redial  | 301  |
| New Call | 302 |
| Hold | 303 |
| Transfer | 304 |
| Call Forward, All | 305 |
| Call Forward, Busy | 306 |
| << | 308 |
| End Call | 309 |
| Conference | 313 |
| Park | 314 |
| DnD | 322 |
| Select | 324 |
| Private | 325 |
| DirTrfr | 327 |
| Dial | 2059 |
| More | 8086 |

## Function Cluster Keys

| Function Key | Key ID |
| :-- | :-- |
| Settings | 1012 |
| Directories | 2012 |
| Applications | 3012 |
| Help pressed twice | 4000 |
| Help pressed once | 4003 |
| Messages | 5012 |

## Function Cluster Menu Items

When a certain menu from the function cluster is on-screen (messages, directories, applications and settings) and the Help key is pressed followed by selecting one of the items in that menu by pressing the Select softkey while the item is highlighted, the following key IDs are sent to the URL designated in the phone's SEP configuration file. 

### Settings Menu Items

| Settings Menu Item | Key ID |
| :-- | :-- |
| 1 User Preferences | 1017 |
| 2 Network Configuration | 1018 |
| 3 Device Configuration | 1019 |
| 4 Security Configuration | 1147 |
| 5 Model Information | 1020 |
| 6 Status | 1021 |
| 7 Applications | 1261 |
| Exit Softkey | 1016 |

#### Unlocked Softkeys in Settings Menu

These are the key IDs for softkeys visible when settings menu is unlocked by * * #.

| Softkey | Key ID |
| :-- | :-- |
| Edit | 1016 |
| Exit | 1066 |
| Erase | 1067 |

#### User Preferences Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 Rings | 1022 |
| ... Default Ring | 1024 |
| ... Line a,b,c... | 1025, 1026, 1027... |
| 2 Background Images | 1139 |
| ... Selection a,b,c... | 1140, 1141, 1142... |
| 3 Audio Preferences | 1116 |
| ... Wideband Headset | 1206 |
| ... Wideband Handset | 1218 |
| 4 Brightness | 1258 |
| ... Softkey Down | 1044 |
| ... Softkey Up | 1045 |
| ... Softkey Save | 1046 |
| ... Sofkey Cancel | 1047 |
| 5 Viewing Angle | 1023 |
| ... Softkey Down | 1044 |
| ... Softkey Up | 1045 |
| ... Softkey Save | 1046 |
| ... Sofkey Cancel | 1047 |

#### Network Configuration Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 IPv4 Configuration | 1244 |
| 2 IPv6 Configuration | 1245 |
| 3 MAC Address | 1050 |
| 4 Host Name | 1051 |
| 5 Operational VLAN ID | 1061 |
| 6 Admin. VLAN ID | 1062 |
| 7 SW Port Configuration | 1091 |
| 8 PC Port Configuration | 1092 |
| 9 PC VLAN | 1184 |

#### Device Configuration Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 Unified CM Configuration | 1161 |
| 2 HTTP Configuration | 1162 |
| 3 Locale Configuration | 1163 |
| 4 UI Configuration | 1168 |
| 5 Media Configuration | 1166 |
| 6 Power Save Configuration | 1164 |
| 7 Ethernet Configuration | 1165 |
| 8 Security Configuration | 1147 |
| 9 QoS Configuration | 1167 |
| 10 Network Configuration | 1193 |

#### Security Configuration Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 Web Access Enabled | 1142 |
| 2 Security Mode | 1143 |
| 3 MIC | 1144 |
| 4 Trust List | 1176 |
| 5 802.1X Authentication | 1210 |
| 6 802.1X Authentication Status | 1211 |

#### Model Information Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 Model Number | 1095 |
| 2 MAC Address | 1050 |
| 3 Load File | 1096 |
| 4 Boot Load ID | 1098 |
| 5 Serial Number | 1099 |
| 6 MIC | 1144 |
| 7 LSC | 1145 |
| 8 Call Control Protocol | 1185 |

#### Status Sub-Menu Key IDs

| Menu Item | Key ID |
| :-- | :-- |
| 1 Status Messages | 1100 |
| 2 Network Statistics | 1101 |
| 3 Firmware Versions | 1117 |
| 4 Expansion Modules | 1186 |
| ... Expansion Module 1 | 1187 |
| ... Expansion Module 2 | 1188 |
| 5 Call Statistics | 1189 |

#### Applications Sub-Menu Softkeys

| Softkey | Key ID |
| :-- | :-- |
| Details | 1262 |
| Exit | 1263 |

### Directories Menu Items

| Directory | Key ID |
| :-- | :-- |
| Missed Calls | 2053 |
| Received Calls | 2054 |
| Placed Calls | 2055 |
| Custom XML Directory 1 | 2056 |
| Custom XML Directory 2 | 2057 |
| Custom XML Directory 3 | 2058 |

## Volume Rocker

| Direction | Key ID |
| :-- | :-- |
| Right (Vol Up) | 9003 |
| Left (Vol Dn) | 9004 |

## Audio Cluster

| Key | Key ID |
| :-- | :-- |
| Headset | 9000 |
| Mute | 9001 |
| Speaker | 9002 |

## Directional Navigation

| Direction | Key ID |
| :-- | :-- |
| Up and Down | 8087 |
| Left | 8164 |
| Right | 8165 |

## Hardware Keys / Other

| Button | Key ID |
| :-- | :-- |
| Hookswitch | 4000 |