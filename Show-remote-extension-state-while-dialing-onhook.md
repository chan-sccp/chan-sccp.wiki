(Java Phones Only)

When dialing 'onhook', it is possible to retrieve the remote extension state and show that information during number completion. It would look something like this:

![ExtensionStateDuringNumberCompletion](images/ExtensionStateDuringNumberCompletion.png)

Note that the 98011 extension is currently 'InUse'.

You need to add/set:
~~~~
<commonProfile>
   ...
   <callLogBlfEnabled>3</callLogBlfEnabled>
   ...
</commonProfile>
~~~~
in the SEP....cnf.xml file.

And you need to have access to the hint information withing the current context to the calling phone (this last part is very important, because only the current context is queried).

Adding a hint to this might look something like this (adapted/depending to your dialplan of course).
~~~~
exten = _98011,hint,SCCP/98011
exten = _98031,hint,SCCP/98011
exten = _98041,hint,SCCP/98011

exten = _980XX, 1   , Dial(SCCP/${EXTEN}, 30)
 same =         n   , Hangup
~~~~
Minor Caveat: the extension state (hint) is queries only once for each digit entered. Once the list is shown the icon information is static. So when the remote party hangs up at this time, you are not informed about the new state. 