Redial Menu
===========
By specifying redial_menu = yes in the device section, the "placed calls" list is shown when pressing the redial button, instead of calling the last dialed number. 

CallListStateUpdate
-------------------
If you enabled callLogBlfEnabled in SEPXXX.cnf.xml under commonProfile,
example:

    <commonProfile>
       <callLogBlfEnabled>3</callLogBlfEnabled>
    </commonProfile>

and you have added hints for your local extension in your dialplan, like:

    exten => _XX.,hint,SCCP/${EXTEN}

Then the placed calls list will include the status of the remote extension, like this:
[[img src=PlacedCalls.jpg alt=PlacedCallsImage]]