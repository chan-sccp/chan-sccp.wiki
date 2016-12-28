## Screenshot Utility
Before you can use phone_screenshot, you will need to setup [phone authorization](../Setup-phone-authorization).

After that has been done, and the phone has been reinitialized. 

You can find the phone_screenshot utility in chan-sccp/contrib/phone_screenshot/
Usage:
```
./phone_screenshot -i 123.123.123.123 -u cisco -p cisco -f screenshot
whereby:
 -i     ip-address
 -u     authentication username
 -p     authentication passowrd
 -f     output filename without extension
```

It will then contact the phone, request a screenshot, and convert the
screenshot if necessary (for 7960/7940) and create the file screenshot.png.

## General Screenshot information
Most Cisco phones have an integrated screenshot function. You can get the screen shot via the phone's webserver. Authentication must be configured and set up!

Screenshots are at http://phone-ip/CGI/Screenshot  

If you get the following error:
~~~~~
<CiscoIPPhoneError Number="0"/>
~~~~~
then authentication is not enabled on the phone. Follow this like to setup [phone authorization](../Setup-phone-authorization)

The phone will return a CiscoIPPhoneImage object with the screenshot in CIP format. With cip2gif.exe from the Cisco IP phone services SDK you can convert this into a gif-file.

Screenshots of phones might come in handy when debugging stuff!

There is also a sourceforge project named CIP-IDLE that offers a replacemnt for cip2gif.exe as well as a utility to creat Idle images for the phones.  
https://sourceforge.net/projects/cipidle/
