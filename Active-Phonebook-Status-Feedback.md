AKA: Call List State Update

You can get active (hint) updates when browsing through your phone-book (like checking missed calls) and while entering an (asterisk) extension manual, just like you would on hinted speeddials. For example you can see if the remote party is (un)available or busy. 

All you have to do, enable the <callLogBlfEnabled> entry in SEPXXX.cnf.xml in the <commonProfile> section, by adding:
```
<commonProfile>
   <callLogBlfEnabled>3</callLogBlfEnabled>
</commonProfile>
```

And you need a hint entry in the dialplan, like so
```
exten => _XX.,hint,SCCP/${EXTEN}
```

Now when you access the phonebook you will get something like:
![CallListStateUpdate](images/CallListStateUpdate.png)
Notice how this remote party seems to be offhook (ie: doing something) at the moment.