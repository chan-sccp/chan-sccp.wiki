# About Cisco™ 7900 Series Key IDs
Most of the 7900 series of phones from Cisco™ include a help key in the middle of the function cluster to the right of the phone. When this key is pressed before another key or pressed alone followed by pausing for 3 seconds the phone sends an ID back to a web server to retrieve text from a help file, usually called "_TelecasterHelpText_". This URL is defined in your SEP configuration file as:

```<informationURL>http://server-name-or-IP/script.php</informationURL>```

### HTTP URL with variables
When the help key is pressed alone followed by a pause, the following is sent:

```_GET /applications/info.php?locale=English_United_States&name=SEP1234567890AB&id=4003```

#### Breaking It Down

| URL part | Refers To |
| :-- | :-- |
| /applications/info.php? | The URL defined in your telephone's configuration "SEP-MAC" file for the "Phone information URL" |
| locale=English_United_States | The locale defined in the telephone's "SEP-MAC" file |
| name=SEP1234567890AB | The MAC address of the telephone that sent the key combination. |
| id=4003 | The ID of the key pressed after help, or the ID of the help key itself, _4003_, if pressed alone. |

This is a listing of IDs for all of the keys on the 7900 series of telephones to assist you if you decide to script against them to provide for additional functionality. You can display helpful information about a key, function or feature like the Cisco Call Manager platform or use the help key like a shift or "feature key" to double the functionality of each key on your telephone.

### Examples:

| Key of interest | Regular Function | When shifted with help, it could... |
| :-- | :-- | :-- |
| "Screen On" Key | Turns the screen on if asleep. (Turns off touch functionality if held down for 60s) | Turn the screen OFF manually. |
| Speed Dial Key | Calls a pre-defined telephone number | Calls an alternate telephone number. |
| Speaker Key | Initiates new call, switches current call audio to loudspeaker, or disconnects ongoing loudspeaker call. | Initiate system-wide page |

As you can see, the possibilities are endless.

A listing of XML commands and functions as well as a description and example for each is available in the Cisco [XML Development Guide](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/8_5_1/xsi_dev_guide/xmlobjects.html#wp1083420), and a listing of service and internal URIs in Cisco's [Phone Services Application Development Notes](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/9-1-1/CUIP_BK_P82B3B16_00_phones-services-application-development-notes/CUIP_BK_P82B3B16_00_phones-services-application-development-notes_chapter_0101.html#CUIP_RF_P990FDC6_00).

***

## 79XX Models without a discreet help key

| Phone Type | Phone Model Number |
| :-- | :-- |
| Single-line Desk Sets | 7902, 7905, 7910, 7911, 7912 |
| Cordless Wi-Fi Phones | 7920, 7921, 7925, 7926 |
| Reception and Retail | 7931 |
| Conference Phones | 7935, 7936, 7937 |

Some 7900 model phones do not include a discreet help key, however, there is a "Help" entry in most of the service menus on these phones. While you cannot script against individual keys on these models, you can direct the user to a specific URL when "Help" is selected from the services menu. The ID sent to the web server for the "Help" menu entry is **4021.**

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
When keys are used for anything other than line or line pool access. Example: BLF, Speed Dial or Visual Parking Lot (Feature available in Chan_SCCP-B channel driver for Asterisk and FreePBX [here](http://chan-sccp-b.sourceforge.net)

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

## Keypad / Dialing Pad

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

## 79XX Softkeys (by Key ID)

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

## Function Cluster

| Function Key | Key ID |
| :-- | :-- |
| Messages | 5012 |
| Directories | 2012 |
| Applications | 3012 |
| Settings | 1012 |
| Help pressed twice | 4000 |
| Help pressed once | 4003 |

## Volume Rocker

| Direction | Key ID |
| :-- | :-- |
| Left (Vol Dn) | 9004 |
| Right (Vol Up) | 9003 |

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
| Right | 8165 |
| Left | 8164 |

## Hardware Keys / Other

| Button | Key ID |
| :-- | :-- |
| Hookswitch | 4000 |

More is on the way! Stay tuned. 10/24/20