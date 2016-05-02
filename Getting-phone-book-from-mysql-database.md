Introduction
------------
Cisco IP telephones have many practical features.  One such feature is the ability to create a custom phone book which can be accessed either via a *DIRECTORY* button, or depending on which model you have, via the *Setup Menu*.  

Once you complete these steps and configure the telephone via its **SEPxxxxxxxxxx.cnf.xml** file, there are no further changes/updates necessary to the telephone itself.  In other words, as you update the respective phone book files containing the names and telephone numbers in your directory, these changes will automatically be reflected on the telephone.  

The following will guide you step-by-step to getting phone book from mysql database.


Files Required
--------------
For this example, you will require 3 files:  **menu.xml**, **menu2.xml** and **search.php** .  These three files need to be stored on a web server accessible by your telephones (not necessarily the public/WAN).

For this purposes of this simple How-To, just follow these steps:


The menu.xml File
----------------------
Create this file using the following format(remember to change the IP address):

    <CiscoIPPhoneMenu> 
      <Prompt>Asterisk Directory</Prompt> 
        <MenuItem> 
          <Name>Search person..</Name> 
          <URL>http://your_web_server_ip/cisco/menu2.xml</URL>
        </MenuItem> 
    </CiscoIPPhoneMenu>


The menu2.xml File
----------------------
Create this file using the following format (remember to change the IP address):

    <CiscoIPPhoneInput>
       <Title>Corporative Directory</Title>
       <Prompt>Search by name</Prompt>
       <URL>http://your_web_server_ip/cisco/search.php</URL>
       <InputItem>
        <DisplayName>Name</DisplayName>
        <QueryStringParam>sn</QueryStringParam>
        <InputFlags>U</InputFlags>
       </InputItem>
    </CiscoIPPhoneInput>


The search.php: File
----------------------
Create this file using the following format (remember to change the IP address):

    <?php
    header ("content-type: text/xml"); 
    // Created by Astiostech 
    // with credit to JOYCE CR, s.r.o. http://www.joyce.cz/produkt-soubory/searching_remote_phonebook_manual.pdf 
    // Make sure you configure the allowable settings only 
    // This script directly integrates with FreePBX and picksup the asterisk.users table 
    // Should work for both device-user mode or extensions mode 
    // Works by searching from anywhere of the person's name 
    // feedback to sanjay@astiostech.com
    // Change here to match the webaddress absolute path 
    $URL = 'http://your_web_server_ip/cisco/';
    // Choose how many results to return if search term produces a lot of output 
    $per_page = '100'; 
    // Change here to match your own passwords 
    $mysql_conn = mysql_connect('localhost', 'yourdbuser', 'yourdbpassword');
    // Dont change anything from here unless you know what you are doing 
    mysql_select_db('asterisk', $mysql_conn );
    $NAME=$_GET["sn"]; 
    $FROM=$_GET["FROM"]; 
    $TO=$_GET["TO"]; 
    if ( ($FROM=='') and ($TO=='') ) 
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
       
        while ($start < ($total + 1)) 
        { 
          $limitstart = 'LIMIT '.$start.','.$per_page; 
          $result = mysql_query("SELECT name,extension 
                                  FROM users 
                                  WHERE name LIKE '%$NAME%' ORDER BY name $limitstart", $mysql_conn); 
          $row = mysql_fetch_row($result); 
          $from = $row[0]; 
          if (($total - $start) < $per_page) { $remain = $total - $start; } 
          for ($i = 1; $i < $remain; ++$i) { $row = mysql_fetch_row($result); } 
          $to = $row[0]; 
    
          print("<SoftKeyItem>\n"); 
          print("\t<Name>"); 
          print($index); 
          print("</Name>\n"); 
          print("\t<URL>"); 
          print($URL."search.php?FROM=".$from."&TO=".$to); 
          print("</URL>\n"); 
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
      $result = mysql_query("SELECT name,extension,extension 
                             FROM users 
                             WHERE name>='$FROM' AND name<='$TO' 
                             ORDER BY name", $mysql_conn); 
       print("\n"); 
       print("<CiscoIPPhoneDirectory>\n"); 
       print("<Title>Directory XYZ</Title>\n"); 
       print("<Prompt>Directory XYZ</Prompt>\n"); 
   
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

Updating the SEPxxxxxxxxxx.cnf.xml -or- XMLDefault.xnf.xml file
---------------------------------------------------------------
In order for the telephone to configure its menu system to use the new directory, you must make sure you update the <DirectoryURL> tag in this file.  The following is an example (remember to change the IP address):

    <directoryURL>http://your_web_server_ip/cisco/menu.xml</directoryURL>


Finished!
---------
That's all there is to it. At this point, you should do a [Basic Reset] or [Factory Reset] on the telephone to allow it to configure itself with the new Directory entries.  You should also be able to view these files via your Internet browser if you want to make sure they are indeed accessible.