General information
----------------------
Cisco IP phones accept custom ring tones in PCM raw format. Wave-Files can easily be converted by using SOX or other audio editing software.

The following requirements apply:

* Raw PCM (no header)
+ 8000 samples per second
+ 8 bits per sample
+ mu-law compression
+ ￼Maximum ring size—16080 samples
+ ￼Minimum ring size—240 samples
+ ￼Number of samples in the ring evenly divisible by 240
+ ￼Ring starts and ends at the zero crossing.
 
The ring list
-------------------
Cisco uses its own syntax for ringtone lists. The config file **ringlist.xml** and the ring tones have to be put into the TFTP folder accessible to the phone. Example:

    <CiscoIPPhoneRingList>
     <Ring>
           <DisplayName>CTU</DisplayName>
           <FileName>ctu.raw</FileName>
     </Ring>
     </CiscoIPPhoneRingList>

Depending on your phone type this files can also be requested as **Ringlist.xml** or **RINGLIST.XML**. On a Unix system it would be best to use a softlink to provide all three filenames (tftp is case sensitive on most systems), like:

    ln -s ringlist.xml Ringlist.xml
    ln -s ringlist.xml RINGLIST.XML
    ln -s ringlist.xml distinctiveringlist.xml
    ln -s ringlist.xml DISTINGTIVERINGLIST.XML
