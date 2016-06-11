- from mailing list - https://sourceforge.net/p/chan-sccp-b/mailman/message/27412327/

Most Cisco phones have an integrated screenshot function. You can get the screen shot via the phone's webserver. Authentication must be configured and set up!

Screenshots are at http://phone-ip/CGI/Screenshot  

If you get the following error:
~~~~~
<CiscoIPPhoneError Number="0"/>
~~~~~
then authentication is not enabled on the phone. _(need to add information on how to enable this)_

The phone will return a CiscoIPPhoneImage object with the screenshot in CIP format. With cip2gif.exe from the Cisco IP phone services SDK you can convert this into a gif-file.

Screenshots of phones might come in handy when debugging stuff!

There is also a sourceforge project named CIP-IDLE that offers a replacemnt for cip2gif.exe as well as a utility to creat Idle images for the phones.  
https://sourceforge.net/projects/cipidle/
