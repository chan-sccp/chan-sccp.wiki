I live in Australia.  Tones in this country are identical/very similar to the UK and NZ, but very different from the US.

I am sick of having to endure US sourced cultural imperialism (:-)to the extent that it happens every time I use the phone, so I decided to do something about it.  It's taken a while to get it right, but it has been a great opportunity to learn more.

I use FreePBX (:-( and have a mix of 7921, 7925, 7940, 7961, 7962 and 7970 phones running SCCP.  FreePBX doesn't have much influence here, so read on if you don't use it but are still interested in getting the tones right.

I have concentrated here on the 7970/7961/7962 phones.  I expect that it will work for most other xml based Cisco phones. The 7940’s are different. The wireless 7921 and 7925 worked too, although you don’t hear the dial tone unless you select a line and then push the central ”select” button, and who does that before you dial using one of these phones? As well their Australian ring is a bit unusual - two rings, but much longer.

This work relates to the _network locale_.  _User locale_ is different and is independent of _network locale_.  For most sites I expect that _user locale_ can be left at the (internal) default of US, which is what I have done.

The tones a user hears are generated in two places, either by Asterisk or the phone itself, depending on the circumstances. 

Firstly, in Asterisk _indications.conf_ contains the tone specifications that Asterisk uses.  It is easy in FreePBX because they are set in Advanced Settings with _"Country Indication Tones"_.  This would look like this in standard Asterisk:

country=au

[au]

description = Australia

ringcadence = 400,200,400,2000

dial = 413+438

busy = 425/375,0/375

ring = 413+438/400,0/200,413+438/400,0/2000

congestion = 425/375,0/375,420/375,0/375

callwaiting = 425/200,0/200,425/200,0/4400

dialrecall = 413+438

record = !425/1000,!0/15000,425/360,0/15000

info = 425/2500,0/500

std = !525/100,!0/100,!525/100,!0/100,!525/100,!0/100,!525/100,!0/100,!525/100

facility = 425

stutter = 413+438/100,0/40

ringmobile = 400+450/400,0/200,400+450/400,0/2000


These would change depending on your country, of course. I know that Asterisk can support multiple countries, but I don’t need to do that. 

The phone generates tones according to the definitions it either has on board (the defaults) or contained in the appropriate place in my case /tftpboot/Australia. The phone is pointed to this location by the entries in SEPMAC.cnf.xml.  In my case:

>  <networkLocale>Australia</networkLocale>
 <networkLocaleInfo>
  <name>Australia</name>
  <uid></uid>
  <version>1.0000</version>
 </networkLocaleInfo>
> 

The version number is optional.  All that happens is the version number is displayed in phone settings.

The files are available from the cisco site, as a registered user.  I had to chop off a few starting characters with a hex editor to make the file able to be read and uncompressed (if unsure google it). There are files for each country and also a combined file containing all the files for all countries.  The package seems to be the same independent of which model you search for.  There are a lot of wav files, a gateway tones file, and three other files: 7960-tones.xml, g3-tones.xml and g4-tones.xml.

These three files are the same xml format, but there are more files in the g3 one than the 7960, and more again in the g4 files.  I think this is because older phones use the 7960 definition, mine (probably) use the g3 definition and newer phones use the g4 definition.  But I'm not sure.  Installing/Changing them all works for me. The two we are interested in (contained identically in each of the three files) are "idial" and" "odial".

If you insert (or already have) two lines into an extension definition in sccp.conf (or sccp_extensions.conf if you've split them out):
secondary_dialtone_digits=9; and
secondary_dialtone_tone=0x22

This will enable you to hear the current internal and outside dial tones that the phone is using.  The first tone you hear is the current "idial" definition, and if you dial 9 then you hear the  current "odial" definition.

I do not use a numbering scheme which requires a 9 to "get an outside line"; I just dial the number.  Consequently I want to change the inside tone definition to use the outside tone definition.  I do this by changing "odial" to "idial" and then the original "idial" I change to "odial", making the original internal tone the external tone and the original external (secondary) tone the internal tone.  Of course there is no need to do this if you use the secondary dialtone in production.  Seems a bit klugy but it works.

Getting the phone to use these new definitions can be a bit fiddly.  If the phone is currently using the internal defaults then you just reboot it (chan_sccp reload SEPMAC.cnf.xml) so it picks up the new locale.  Otherwise you have to revert to the internals (by commenting out the locale in SEPMAC) and reboot, and then set back to the ones just loaded in tftp by changing the SEPMAC file and rebooting.  I thought at one point you had to factory reset, but I don't think that is necessary.

You can check that you have the right tones by comparing tones by dialing 9 if you have the above entries in sccp.conf. Remove them later if you don’t need them!

Hopefully you will hear all the tones the way you want, and the phone rings the way you want too (the selection of chirps in user preferences changes only the tone of the locale ring.  If you have custom rings these also appear).  
