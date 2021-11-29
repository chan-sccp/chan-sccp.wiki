Introduction
------------
Cisco IP telephones have many practical features.  One such feature is the ability to create a custom phone book which can be accessed either via a *DIRECTORY* button, or depending on which model you have, via the *Setup Menu*.  

Once you complete these steps and configure the telephone via its **SEPxxxxxxxxxx.cnf.xml** file, there are no further changes/updates necessary to the telephone itself.  In other words, as you update the respective phone book files containing the names and telephone numbers in your directory, these changes will automatically be reflected on the telephone.  

The following will guide you step-by-step to getting phone book from mysql database.

Files Required
--------------
For this example, you will require 3 files:  
* menu.xml
* menu2.xml
* search.php

These three files need to be stored on a web server accessible by your telephones (not necessarily the public/WAN). If you're running the FreePBX distro, you can use its webserver by putting them in the /var/www/html/cisco directory.

For this purposes of this simple How-To, just follow these steps:

The menu.xml File
----------------------
Create this file using the following format(remember to change the IP address):

```xml
<CiscoIPPhoneMenu>
  <Title>Asterisk Directory</Title>
  <MenuItem>
      <Name>Search person..</Name>
      <URL>http://[your_web_server_ip]/cisco/menu2.xml</URL>
  </MenuItem>
</CiscoIPPhoneMenu>
```
Note: This Menu will be added to the phonebook (Missed/ReceivedCalls/Placed Calls) menu already present in the phone.

The menu2.xml File
----------------------
Create this file using the following format (remember to change the IP address):

```xml
<CiscoIPPhoneInput>
  <Title>Corporative Directory</Title>
  <Prompt>Search by name</Prompt>
  <URL>http://[your_web_server_ip]/cisco/search.php</URL>
  <InputItem>
    <DisplayName>Name</DisplayName>
    <QueryStringParam>sn</QueryStringParam>
    <InputFlags>U</InputFlags>
  </InputItem>
</CiscoIPPhoneInput>
```

The search.php: File
----------------------
Create this file using the following format (remember to change the IP address):

```php
<?php
header ("content-type: text/xml");
// Created by Astiostech and modified by Christian Gutierrez
// with credit to JOYCE CR, s.r.o. http://www.joyce.cz/produkt-soubory/searching_remote_phonebook_manual.pdf
// Make sure you configure the allowable settings only
// This script directly integrates with FreePBX and picks up the asterisk.users table
// Should work for both device-user mode or extensions mode
// Works by searching from anywhere of the person's name
// feedback to sanjay@astiostech.com

// Change here to match the webaddress absolute path
$URL = 'http://your_web_server_ip/cisco/';

// Choose how many results to return if search term produces a lot of output
$per_page = '32';

// Change here to match your own passwords
$mysql_conn = mysql_connect('localhost', 'yourdbuser', 'yourdbpassword');

// Dont change anything from here unless you know what you are doing
mysql_select_db('asterisk', $mysql_conn );

$NAME=$_GET["sn"];
$page = $_GET['page'];

if ( ($page=='') ) 
{ 
   //check to see how many 
   $result= mysql_query("SELECT count(users.name) as total 
                         FROM users 
                         WHERE users.name LIKE '%$NAME%' ", $mysql_conn); 
   $howmany = mysql_fetch_row($result);
   if ($howmany[0] > $per_page) 
   { 
      $start = 0; 
      $index = 0; 
      $total = $howmany[0]; 
      $remain = $per_page; 
      print("\n"); 
      print("<CiscoIPPhoneDirectory>\n");
      print("<Title>Directorio FSM</Title>\n"); 
      print("<Prompt>Directorio FSM</Prompt>\n");
      print("<DirectoryEntry>\n");
      print("<Name>Num.coincidences > 32 </Name>\n");
      print("</DirectoryEntry>\n");
      while ($start < ($total + 1)) 
      { 
         print("<SoftKeyItem>\n"); 
         print("\t<Name>"); 
         print($index); 
         print("</Name>\n"); 
         print("\t<URL>"); 
         print($URL."search.php?page=".$index."&amp;sn=".$NAME);
         print("</URL>\n"); 
         print("<Position>");
         print($index+1);
         print("</Position>");
         print("</SoftKeyItem>\n");
         $start = $start + $per_page; 
         $index = $index+1;
      } 
      print("</CiscoIPPhoneDirectory>\n"); 
   } else {
      $result = mysql_query("SELECT name,extension,extension 
                             FROM users 
                             WHERE users.name LIKE '%$NAME%' 
                             ORDER BY name ", $mysql_conn); 
      print("\n"); 
      print("<CiscoIPPhoneDirectory>\n");
      print("<Title>Directorio FSM</Title>\n"); 
      print("<Prompt>Directorio FSM</Prompt>\n");	
      while($row = mysql_fetch_row($result)) 
      { 
         print("<DirectoryEntry>\n"); 
         print("\t<Name>"); 
         print($row[0]."- ".$row[1] ); 
         print("</Name>\n"); 
         print("\t<Telephone>"); 
         print($row[2]); 
         print("</Telephone>\n"); 
         print("</DirectoryEntry>\n"); 
      } 
      print("</CiscoIPPhoneDirectory>\n"); 
   }
} else {
   $OFFSET = $page * $per_page;
   $sql = "SELECT name,extension,extension 
           FROM users 
           WHERE name LIKE '%$NAME%' 
           ORDER BY name
           LIMIT $OFFSET, $per_page";
   $result = mysql_query($sql, $mysql_conn); 
   print("\n"); 
   print("<CiscoIPPhoneDirectory>\n"); 
   print("<Title>Directorio FSM</Title>\n"); 
   print("<Prompt>Directorio FSM</Prompt>\n");
   while($row = mysql_fetch_row($result)) 
   { 
      print("<DirectoryEntry>\n"); 
      print("\t<Name>"); 
      print($row[0]."- ".$row[1] ); 
      print("</Name>\n"); 
      print("\t<Telephone>"); 
      print($row[2]); 
      print("</Telephone>\n"); 
      print("</DirectoryEntry>\n"); 
   } 
   print("</CiscoIPPhoneDirectory>\n"); 
}
?>
```

Updating the SEPxxxxxxxxxx.cnf.xml -or- XMLDefault.xnf.xml file
---------------------------------------------------------------
In order for the telephone to configure its menu system to use the new directory, you must make sure you update the <DirectoryURL> tag in this file.

### Static Config:
If you're using static config files, you can just enter the URL directly. The following is an example (remember to change the IP address):

```xml
<directoryURL>http://[your_web_server_ip]/cisco/menu.xml</directoryURL>
```

### Realtime Config
If you're using a realtime database, any manual changes to the config XML files will be overwritten. 
1. Go to 'SCCP Connectivity' > 'Server Config'
2. Select the 'SCCP Device URL' tab 
3. Enter your directory URL (http://[your_web_server_ip]/cisco/menu.xml) into the 'Phone directory service URL' box
4. Click 'Submit'
5. Go to 'SCCP Connectivity' > 'Phones Manager'
6. Select the 'SCCP Phone' tab
7. Select all of your phones
8. Click the 'Create CNF' button
9. Click the 'Reset Device' button

Finished!
---------
That's all there is to it. At this point, you should do a [[Basic Reset]] on the telephone to allow it to configure itself with the new Directory entries.  You should also be able to view these files via your Internet browser if you want to make sure they are indeed accessible.