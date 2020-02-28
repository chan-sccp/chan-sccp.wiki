For some of the phone functionality you will need to setup authentication. For example to take phone screenshots or push XML toward the phone. 

You will need to point `<authenticationURL></authenticationURL>` entry in the xml.cnf file to a valid webserver location. 

The page pointed at by <authenticationURL> must return the string "AUTHORIZED" 
(either by default or after checking the username/password combination). It
can be as simple as a file containing the word "AUTHORIZED".

For example:
```php
<?php
     print "AUTHORIZED";
     exit;
?>
```

You can check if it is working, by visiting http://[..phone-ip...]/CGI/Screenshot 

If you get the following error:
~~~~~
<CiscoIPPhoneError Number="0"/>
~~~~~
then authentication is not enabled on the phone.
