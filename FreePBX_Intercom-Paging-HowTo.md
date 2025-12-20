Initial version published here by p_lindheimer:
- https://community.freepbx.org/t/sccp-cisco-phone-paging-intercom/3503

**1. Configure your paging group in FreePBX** 
  Note - Add a single phone to test with and add as system resources allow – paging is VERY system resource intense so paging 100 phones all at once can have bad results.

**2a. Add the following to /etc/asterisk/extensions_custom.conf:**

```
[macro-sccp_aa1w]             ; auto_answer 1 way communication (receive only)
exten => s, 1, Set(AUTO_ANSWER=2way)

[macro-sccp_aa2w]             ; auto_answer 2 way communication
exten => s, 1, Set(AUTO_ANSWER=2way)
```
If you want to suppress the ringing you can add:
```
exten => s, n, Set(ALERT_INFO=Off);
```
To these macro's.

**In CLI… we need to instruct freepbx how to auto answer an sccp extension when included in a paging group. To do this we need to add an entry in the ASTDB for each extension in question. We do this by:

```
database put DEVICE/[EXTENSION]/autoanswer macro sccp_aa1w
```
or
```
database put DEVICE/[EXTENSION]/autoanswer macro sccp_aa2w
```
depending if you want 1 way (aa1w) or 2 way (aa2w) communication during paging. When a larger group of phones are paged i would recommend "aa1w". Note: Replace "[EXTENSION]" with the number of the extension you are adding. Example for extension 1234:
```
database put DEVICE/1234/autoanswer macro sccp_aa1w
```
**To remove the auto_answer from an extension in the database:**

~~~~~~
database del DEVICE/[EXTENSION]/autoanswer macro
~~~~~~


Different Solution (Using the Multicasting & XML-push instead)
--------------------------------------------------------------
Add a multicast transmission extension to the dialplan:
```
exten => 500,n,Page(MulticastRTP/basic/239.0.0.1:1234);
```

Push an XML Message to the phones that want to start listening:
```
<CiscoIPPhoneExecute\>
<ExecuteItem Priority="0" URL="RTPMRx:239.0.0.1:1234:50"/\>
</CiscoIPPhoneExecute\>
```

Dial extension 500 

See: [Multicast-Paging](Multicast-Paging) for Working Script