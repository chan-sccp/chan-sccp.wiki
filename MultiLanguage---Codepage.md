The older phones, like the 7940/60 cannot display UTF-8 characters. However
when they switch locale's, they also switch codepage. For example for
european languages the iso-8859-1 codepage is used, whereas in Russia the
cp1251 codepage is needed.

So to be able to portray the buttonnames and device descriptions in the
right codepage, you need to set the phonecodepage parameters in sccp.conf.
This can be done on a global level or on a per device level.

Like so:
```ini
[general]
...
phonecodepage=cp1251
...

[SEP001BC01E4763]
devicetype=7960
...
phonecodepage=cp1251			; setting the russian codepage
...
```

SEP001BC01E4763.cnf.xml:
```xml
...
  <userLocale>
    <name>Russian_Russian_Federation</name>
    <uid>1</uid>
    <langCode>ru_US</langCode>
    <version>9.4.0.1</version>
    <winCharSet>cp1251</winCharSet>    <!-- this is the codepage used by this device -->
  </userLocale>
...
```

The chan-sccp driver will use the libiconv package to convert the UTF-8
characters read from the sccp.conf file and change them into the codepage
set before sending them to one of these older devices. (This conversion is
not required for the newer phones of course.).

Results:

lang    | phonecodepage | cnf.xml winCharSet |image
------- | ------------- | ------------------ | ---------------------------------------
latin1  | iso-8859-1    | iso-8859-1         | ![ISO8859-1](images/7960_latin1_cp.png)
russian | cp1251        | cp1251             | ![CP1251](images/7960_russian_cp.png)
 | | | | <small>(people: we could use a couple more nice examples for example finish, hebrew, japanese)</small>

Note: You need to make sure the phone's locale has been updated before
making this change, for it to work, because a character set is required on
the phone.

## Figure out your locale/codepage
Go to your tftp/language directory and use the iconv command line tool to convert SCCP-dictionary.xml to something that is readable in your language (ie:It should match the content of SCCP-dictionary.utf-8.xml).

To get a list of possible conversions: `iconv --list`
To try out one of them: `iconv --from cp1251 --to utf8 SCCP-dictionary.xml

### Realtime DB

If you are using a realtime database and need the `phonecodepage` column per
device, then make sure the table collation and character set are in UTF-8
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
