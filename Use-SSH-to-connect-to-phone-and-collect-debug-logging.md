### Establish an SSH/Telnet Connection

You need to setup a ssh username / password in the SEP...cnf.xml file. You can set whichever username/password combination you like (and should not use these defaults). In the table below cisco/cisco is assumed.
```xml
<device>
  ...
  <sshUserId>cisco</sshUserId>
  <sshPassword>cisco</sshPassword>
  ...
  <vendorConfig>
      <sshAccess>0</sshAccess>
  </vendorConfig>
  ...
</device>
```
You can also provide an 'authorized_keys' file in your tftp directory, containing your ssh public key entry, so that you can connect using RSA/DSA keys.

### SSH Client to use
Some of the older models use a somewhat broken version of dropbear ssh (Dropbear column below). To be able to connect to them you need to use the dropbear ssh client. Using openssh or some other ssh client will not work on them.

### Model specific logins available

| Model         | SSH Log-in           | Secundary Log-in  | Debug Settings         | Dumping log           | Dropbear
| ------------- | -------------------- | ----------------- | ---------------------- | --------------------- | --------
| 6921/41/45/61 | cisco/cisco          | admin/[null]      | debug tftp events      | set trace             |
|               |                      |                   | debug sccp messages    |                       |
|               |                      |                   | debug ephone register  |                       |
| 6901/6911     | cisco/cisco          | [none required]   | debug tftp events      | set trace             |
|               |                      |                   | debug sccp messages    |                       |
|               |                      |                   | debug ephone register  |                       |
| 796x/java     | cisco/cisco          | debug/debug       | jvm logging level NONE | show strace           | X
|               |                      |                   | debug jvm SCCP debug   |                       | 
|               |                      |                   | debug jvm XML debug    |                       | 
|               |                      | debug/debug       |                        | auto                  | X
| 797x/java     | cisco/cisco          | default/user      | debuggsh               | strace                | X
|               |                      |                   | jvm logging level NONE |                       | 
|               |                      |                   | debug jvm SCCP debug   |                       | 
|               |                      |                   | debug jvm XML debug    |                       | 
|               |                      |                   | debug jvm SCCP debug   |                       | 
|               |                      |                   | debug jvm XML debug    |                       | 
|               |                      |                   | quit                   |                       | 
|               |                      | debug/debug       |                        | auto                  | X
| 8941/8945     | cisco/cisco          | [none required]   | spy CMM 0              | debug telephony verbose | 
|               |                      |                   | spy WEBLITE 2          |                       | 
|               |                      |                   | spy ACCU 2             |                       | 
|               |                      |                   | spy TSTN 2             |                       | 
|               |                      |                   | spy PSCCP 0            |                       | 
|               |                      |                   | spy PFS 0              |                       | 
|               |                      |                   | spy SECD 0             |                       | 
|               |                      |                   | spy CLOG 3             |                       | 
|               |                      |                   | spy TUIU 3             |                       | 
|               |                      |                   | spy CMMT 3             |                       | 
|               |                      |                   | spy PXMAN 3            |                       | 
|               |                      |                   | spy EHS 3              |                       | 
|               |                      |                   | spy AWBU 3             |                       | 
|               |                      |                   | spy URL  3             |                       | 
|               |                      |                   | spy DLMM 3             |                       | 
|               |                      |                   | spy AMXU 3             |                       | 
|               |                      |                   | spy SIP  3             |                       | 
|               |                      |                   | spy CUVA 3             |                       | 
|               |                      |                   | spy AMMU 3             |                       | 
|               |                      |                   | spy VVMU 3             |                       | 
|               |                      |                   | spy VPN  3             |                       | 
