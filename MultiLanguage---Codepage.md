The older phones, like the 7940/60 cannot display UTF-8 characters. However
when they switch locale's, they also switch codepage. For example for
european languages the ISO8859-1 codepage is used, whereas in Russia the
CP1251 codepage is needed.

So to be able to portray the buttonnames and device descriptions in the
right codepage, you need to set the phonecodepage parameters in sccp.conf.
This can be done on a global level or on a per device level.

Like so:
```
[general]
...
phonecodepage=CP1251
...

[SEP001BC01E4763]
devicetype=7960
...
phonecodepage=CP1251			; setting the russian codepage
...
```

SEP001BC01E4763.cnf.xml:
```
  <userLocale>
    <name>English_United_States</name>
    <uid>1</uid>
    <langCode>en_US</langCode>
    <version>9.4.0.1(3)</version>
    <winCharSet>iso-8859-1</winCharSet>    <!-- this is the codepage used by this device -->
  </userLocale>
  <networkLocaleInfo>
    <name>United_States</name>
    <uid>64</uid>
    <version>9.4.0.1(3)</version>
  </networkLocaleInfo>
```

The chan-sccp driver will use the libiconv package to convert the UTF-8
characters read from the sccp.conf file and change them into the codepage
set before sending them to one of these older devices. (This conversion is
not required for the newer phones of course.).

Results:
phonecodepage=ISO8859-1 showing of the accented characters

![ISO8859-1](images/7960_latin1_cp.png)

phonecodepage=CP1251 displaying russian

![CP1251](images/7960_russian_cp.png)

![CP1251](images/7940_russian_working.png)

Note: You need to make sure the phone's locale has been updated before
making this change, for it to work, because a character set is required on
the phone.

### Realtime DB

If you are using a realtime database and need the pjhonecodepage setting per
device, please make sure it's table collation and character set are in UTF-8
format. And that that `dbcharset` is set to `utf8` in the res_config_xxxx.conf
you are using.

For example to switch character sets in Mysql you can do:
```
ALTER TABLE sccpdevice DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
ALTER TABLE sccpdevice ADD COLUMN `phonecodepage` varchar(50) DEFAULT NULL,
```
And set res_config_mysql.conf:
```
[general]
...
dbcharset=utf8
```
