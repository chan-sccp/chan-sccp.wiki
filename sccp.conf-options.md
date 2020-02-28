*sccp.conf options*


**[general] section**

<table>
<tr><td><b>parameter</b></td><td><b>default</b></td><td><b>format</b></td><td><b>required</b></td><td><b>status</b></td></tr>
<tr><td></td><td colspan='4'><b>description</b></td></tr>
<tr class=option_row id='debug'>
<td class='name'>debug</td><td class='default_value'>core</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='debug' colspan='4'><small>console debug level or categories.<br>examples: debug = 11; debug = mwi,event,core; debug = all; debug = none or 0.<br>possible categories:.<br>core, hint, rtp, device, line, action, channel, cli, config, feature, feature_button, softkey, indicate, pbx.<br>socket, mwi, event, adv_feature, conference, buttontemplate, speeddial, codec, realtime, lock, parkinglot, newcode, high, all, none.<br></small></td>
</tr>
<tr class=option_row id='servername'>
<td class='name'>servername</td><td class='default_value'>Asterisk</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='servername' colspan='4'><small>show this name on the device registration.<br></small></td>
</tr>
<tr class=option_row id='keepalive'>
<td class='name'>keepalive</td><td class='default_value'>60</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='keepalive' colspan='4'><small>Phone keep alive message every 60 secs. Used to check the voicemail and keep an open connection between server and phone (nat)..<br>Don't set any lower than 60 seconds..<br></small></td>
</tr>
<tr class=option_row id='context'>
<td class='name'>context</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='context' colspan='4'><small>pbx dialplan context.<br></small></td>
</tr>
<tr class=option_row id='dateformat'>
<td class='name'>dateformat</td><td class='default_value'>M/D/Y</td>
<td class='format'>max length:7</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dateformat' colspan='4'><small>M-D-Y in any order. Use M/D/YA (for 12h format).<br></small></td>
</tr>
<tr class=option_row id='bindaddr'>
<td class='name'>bindaddr</td><td class='default_value'>0.0.0.0</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='bindaddr' colspan='4'><small>replace with the ip address of the asterisk server (RTP important param).<br></small></td>
</tr>
<tr class=option_row id='port'>
<td class='name'>port</td><td class='default_value'>2000</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='port' colspan='4'><small>listen on port 2000 (Skinny, default).<br></small></td>
</tr>
<tr class=option_row id='disallow'>
<td class='name'>disallow</td><td class='default_value'>all</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>First disallow all codecs, for example 'all', then allow codecs in order of preference (Multiple lines allowed).<br></small></td>
<tr class=option_row id='allow'>
<td class='name'>allow</td><td class='default_value'>ulaw,alaw</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>First disallow all codecs, for example 'all', then allow codecs in order of preference (Multiple lines allowed).<br></small></td>
</tr>
<tr class=option_row id='deny'>
<td class='name'>deny</td><td class='default_value'>0.0.0.0/0.0.0.0</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='deny|permit' colspan='4'><small>Deny every address except for the only one allowed. example: '0.0.0.0/0.0.0.0'.<br>Accept class C 192.168.1.0 example '192.168.1.0/255.255.255.0'.<br>You may have multiple rules for masking traffic..<br>Rules are processed from the first to the last..<br>This General rule is valid for all incoming connections. It's the 1st filter..<br>using 'internal' will allow the 10.0.0.0, 172.16.0.0 and 192.168.0.0 networks.<br></small></td>
<tr class=option_row id='permit'>
<td class='name'>permit</td><td class='default_value'>internal</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='deny|permit' colspan='4'><small>Deny every address except for the only one allowed. example: '0.0.0.0/0.0.0.0'.<br>Accept class C 192.168.1.0 example '192.168.1.0/255.255.255.0'.<br>You may have multiple rules for masking traffic..<br>Rules are processed from the first to the last..<br>This General rule is valid for all incoming connections. It's the 1st filter..<br>using 'internal' will allow the 10.0.0.0, 172.16.0.0 and 192.168.0.0 networks.<br></small></td>
</tr>
<tr class=option_row id='localnet'>
<td class='name'>localnet</td><td class='default_value'>internal</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='localnet' colspan='4'><small>All RFC 1918 addresses are local networks, example '192.168.1.0/255.255.255.0'.<br></small></td>
</tr>
<tr class=option_row id='externip'>
<td class='name'>externip</td><td class='default_value'>0.0.0.0</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='externip' colspan='4'><small>External IP Address of the firewall, required in case the PBX is running on a seperate host behind it. IP Address that we're going to use when setting up the RTP media stream for the pbx source address..<br></small></td>
</tr>
<tr class=option_row id='externhost'>
<td class='name'>externhost</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='externhost' colspan='4'><small>Resolve Hostname (if dynamic) that we're going to resolve when setting up the RTP media stream (only active if externip=0.0.0.0 and host is natted.).<br></small></td>
</tr>
<tr class=option_row id='externrefresh'>
<td class='name'>externrefresh</td><td class='default_value'>60</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='externrefresh' colspan='4'><small>Expire time in seconds for the hostname (dns resolution).<br></small></td>
</tr>
<tr class=option_row id='firstdigittimeout'>
<td class='name'>firstdigittimeout</td><td class='default_value'>16</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='firstdigittimeout' colspan='4'><small>Dialing timeout for the 1st digit.<br></small></td>
</tr>
<tr class=option_row id='digittimeout'>
<td class='name'>digittimeout</td><td class='default_value'>8</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='digittimeout' colspan='4'><small>More digits.<br></small></td>
</tr>
<tr class=option_row id='digittimeoutchar'>
<td class='name'>digittimeoutchar</td><td class='default_value'>#</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='digittimeoutchar' colspan='4'><small>You can force the channel to dial with this char in the dialing state.<br></small></td>
</tr>
<tr class=option_row id='recorddigittimeoutchar'>
<td class='name'>recorddigittimeoutchar</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='recorddigittimeoutchar' colspan='4'><small>You can force the channel to dial with this char in the dialing state.<br></small></td>
</tr>
<tr class=option_row id='simulate_enbloc'>
<td class='name'>simulate_enbloc</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='simulate_enbloc' colspan='4'><small>Use simulated enbloc dialing to speedup connection when dialing while onhook (older phones).<br></small></td>
</tr>
<tr class=option_row id='ringtype'>
<td class='name'>ringtype</td><td class='default_value'>outside</td>
<td class='format'><small>potential values:[Ring Off, Inside, Outside, Feature, Silent/FlashOnly, Urgent, Bellcore1, Bellcore2, Bellcore3, Bellcore4, Bellcore5]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='ringtype' colspan='4'><small>Ringtype for incoming calls (default='outside').<br></small></td>
</tr>
<tr class=option_row id='autoanswer_ring_time'>
<td class='name'>autoanswer_ring_time</td><td class='default_value'>1</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='autoanswer_ring_time' colspan='4'><small>Ringing time in seconds for the autoanswer..<br></small></td>
</tr>
<tr class=option_row id='autoanswer_tone'>
<td class='name'>autoanswer_tone</td><td class='default_value'>Zip</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='autoanswer_tone' colspan='4'><small>Autoanswer confirmation tone. For a complete list of tones: `grep SKINNY_TONE_ sccp_enum.in.`.<br>not all the tones can be played in a connected state, so you have to try..<br></small></td>
</tr>
<tr class=option_row id='remotehangup_tone'>
<td class='name'>remotehangup_tone</td><td class='default_value'>Zip</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='remotehangup_tone' colspan='4'><small>Passive hangup notification. 0 for none.<br></small></td>
</tr>
<tr class=option_row id='transfer'>
<td class='name'>transfer</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='transfer' colspan='4'><small>enable or disable the transfer capability. It does remove the transfer softkey (you can do that manually).<br></small></td>
</tr>
<tr class=option_row id='transfer_tone'>
<td class='name'>transfer_tone</td><td class='default_value'>0</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='transfer_tone' colspan='4'><small>Confirmation tone on transfer. Works only between SCCP devices.<br></small></td>
</tr>
<tr class=option_row id='transfer_on_hangup'>
<td class='name'>transfer_on_hangup</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='transfer_on_hangup' colspan='4'><small>Complete transfer on hangup, without pressing transfer a second time..<br>Will complete transfer, when the transferer puts the receiver on hook, after the destination has been reached..<br>To cancel the transfer, either press resume on the transfered channel, press the 'endcall' softkey, or have the receiving party hangup first..<br></small></td>
</tr>
<tr class=option_row id='dnd_tone'>
<td class='name'>dnd_tone</td><td class='default_value'>Silence</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dnd_tone' colspan='4'><small>Sets to 0 to disable the dnd tone.<br></small></td>
</tr>
<tr class=option_row id='callwaiting_tone'>
<td class='name'>callwaiting_tone</td><td class='default_value'>Call Waiting Tone</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callwaiting_tone' colspan='4'><small>Sets to 0 to disable the callwaiting tone.<br></small></td>
</tr>
<tr class=option_row id='callwaiting_interval'>
<td class='name'>callwaiting_interval</td><td class='default_value'>0</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callwaiting_interval' colspan='4'><small>Callwaiting ring interval in seconds. Set to 0 to disable the callwaiting ringing interval..<br></small></td>
</tr>
<tr class=option_row id='musicclass'>
<td class='name'>musicclass</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='musicclass' colspan='4'><small>Sets the default music on hold class.<br></small></td>
</tr>
<tr class=option_row id='language'>
<td class='name'>language</td><td class='default_value'>en</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='language' colspan='4'><small>Default language setting.<br></small></td>
</tr>
<tr class=option_row id='callevents'>
<td class='name'>callevents</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callevents' colspan='4'><small>Generate manager events when phone.<br>Performs events (e.g. hold).<br></small></td>
</tr>
<tr class=option_row id='accountcode'>
<td class='name'>accountcode</td><td class='default_value'>skinny</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='accountcode' colspan='4'><small>Accountcode to ease billing.<br></small></td>
</tr>
<tr class=option_row id='sccp_tos'>
<td class='name'>sccp_tos</td><td class='default_value'>0x68</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='sccp_tos' colspan='4'><small>Sets the default sccp signaling packets Type of Service (TOS)  (defaults to 0x68 = 01101000 = 104 = DSCP:011010 = AF31).<br>Others possible values : [CS?, AF??, EF], [0x??], [lowdelay, throughput, reliability, mincost(solaris)], none.<br></small></td>
</tr>
<tr class=option_row id='sccp_cos'>
<td class='name'>sccp_cos</td><td class='default_value'>4</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='sccp_cos' colspan='4'><small>sets the default sccp signaling packets Class of Service (COS)..<br></small></td>
</tr>
<tr class=option_row id='audio_tos'>
<td class='name'>audio_tos</td><td class='default_value'>0xB8</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='audio_tos' colspan='4'><small>sets the default audio/rtp packets Type of Service (TOS) (defaults to 0xb8 = 10111000 = 184 = DSCP:101110 = EF).<br></small></td>
</tr>
<tr class=option_row id='audio_cos'>
<td class='name'>audio_cos</td><td class='default_value'>6</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='audio_cos' colspan='4'><small>sets the default audio/rtp packets Class of Service (COS)..<br></small></td>
</tr>
<tr class=option_row id='video_tos'>
<td class='name'>video_tos</td><td class='default_value'>0x88</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='video_tos' colspan='4'><small>sets the default video/rtp packets Type of Service (TOS) (defaults to 0x88 = 10001000 = 136 = DSCP:100010 = AF41).<br></small></td>
</tr>
<tr class=option_row id='video_cos'>
<td class='name'>video_cos</td><td class='default_value'>5</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='video_cos' colspan='4'><small>sets the default video/rtp packets Class of Service (COS)..<br></small></td>
</tr>
<tr class=option_row id='echocancel'>
<td class='name'>echocancel</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='echocancel' colspan='4'><small>sets the phone echocancel for all devices.<br></small></td>
</tr>
<tr class=option_row id='silencesuppression'>
<td class='name'>silencesuppression</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='silencesuppression' colspan='4'><small>sets the silence suppression for all devices.<br>we don't have to trust the phone ip address, but the ip address of the connection.<br></small></td>
</tr>
<tr class=option_row id='trustphoneip'>
<td class='name'>trustphoneip</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='trustphoneip' colspan='4'><small>(OBSOLETE) The phone has a ip address. It could be private, so if the phone is behind NAT..<br></small></td>
</tr>
<tr class=option_row id='earlyrtp'>
<td class='name'>earlyrtp</td><td class='default_value'>progress</td>
<td class='format'><small>potential values:[Immediate, OffHook, Dialing, Ringout, Progress, None]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='earlyrtp' colspan='4'><small>valid options: none, offhook, immediate, dial, ringout and progress..<br>The audio stream will be open in the 'progress' state by default. Immediate forces overlap dialing..<br></small></td>
</tr>
<tr class=option_row id='dnd'>
<td class='name'>dnd</td><td class='default_value'>on</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dnd' colspan='4'><small>(OBSOLETE) Turn on the dnd softkey for all devices. Valid values are 'off', 'on' (replaced by in favor of 'dndFeature')..<br></small></td>
</tr>
<tr class=option_row id='dndFeature'>
<td class='name'>dndFeature</td><td class='default_value'>on</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dndFeature' colspan='4'><small>Turn on the dnd softkey for all devices. Valid values are 'off', 'on'..<br></small></td>
</tr>
<tr class=option_row id='private'>
<td class='name'>private</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='private' colspan='4'><small>permit the private function softkey.<br></small></td>
</tr>
<tr class=option_row id='mwilamp'>
<td class='name'>mwilamp</td><td class='default_value'>on</td>
<td class='format'><small>potential values:[Off, On, Wink, Flash, Blink, Hold, Ring, Custom1, Custom2]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='mwilamp' colspan='4'><small>Set the MWI lamp style when MWI active to on, off, wink, flash or blink.<br></small></td>
</tr>
<tr class=option_row id='mwioncall'>
<td class='name'>mwioncall</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='mwioncall' colspan='4'><small>Set the MWI on call..<br></small></td>
</tr>
<tr class=option_row id='blindtransferindication'>
<td class='name'>blindtransferindication</td><td class='default_value'>ring</td>
<td class='format'><small>potential values:[RING, MOH]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='blindtransferindication' colspan='4'><small>moh or ring. the blind transfer should ring the caller or just play music on hold.<br></small></td>
</tr>
<tr class=option_row id='cfwdall'>
<td class='name'>cfwdall</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdall' colspan='4'><small>activate the callforward ALL stuff and softkeys.<br></small></td>
</tr>
<tr class=option_row id='cfwdbusy'>
<td class='name'>cfwdbusy</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdbusy' colspan='4'><small>activate the callforward BUSY stuff and softkeys.<br></small></td>
</tr>
<tr class=option_row id='cfwdnoanswer'>
<td class='name'>cfwdnoanswer</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdnoanswer' colspan='4'><small>activate the callforward NOANSWER stuff and softkeys.<br></small></td>
</tr>
<tr class=option_row id='nat'>
<td class='name'>nat</td><td class='default_value'>auto</td>
<td class='format'><small>potential values:[Auto, Off, (Auto)Off, On, (Auto)On]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='nat' colspan='4'><small>Global NAT support..<br></small></td>
</tr>
<tr class=option_row id='directrtp'>
<td class='name'>directrtp</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directrtp' colspan='4'><small>This option allow devices to do direct RTP sessions..<br></small></td>
</tr>
<tr class=option_row id='allowoverlap'>
<td class='name'>allowoverlap</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='allowoverlap' colspan='4'><small>Enable overlap dialing support. If enabled, starts dialing immediately and sends remaing digits as DTMF/inband..<br>Use with extreme caution as it is very dialplan and provider dependent..<br></small></td>
</tr>
<tr class=option_row id='callgroup'>
<td class='name'>callgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callgroup' colspan='4'><small>We are in caller groups 1,3,4. Valid for all lines.<br></small></td>
</tr>
<tr class=option_row id='pickupgroup'>
<td class='name'>pickupgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='pickupgroup' colspan='4'><small>We can do call pick-p for call group 1,3,4,5. Valid for all lines.<br></small></td>
</tr>
<tr class=option_row id='directed_pickup'>
<td class='name'>directed_pickup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup' colspan='4'><small>enable/disable Pickup button to do directed pickup from a specific extension..<br></small></td>
</tr>
<tr class=option_row id='directed_pickup_context'>
<td class='name'>directed_pickup_context</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup_context' colspan='4'><small>context where direct pickup search for extensions. If not set, the current context of the picking line will be used..<br></small></td>
</tr>
<tr class=option_row id='directed_pickup_modeanswer'>
<td class='name'>directed_pickup_modeanswer</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup_modeanswer' colspan='4'><small>(DEPRECATED) Automatically Answer when using Directed Pickup. (default=on) (Replaced by in favor of pickup_modeanswer)..<br></small></td>
</tr>
<tr class=option_row id='pickup_modeanswer'>
<td class='name'>pickup_modeanswer</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='pickup_modeanswer' colspan='4'><small>Automatically Answer when using Directed Pickup. (default=on).<br></small></td>
</tr>
<tr class=option_row id='callhistory_answered_elsewhere'>
<td class='name'>callhistory_answered_elsewhere</td><td class='default_value'>Ignore</td>
<td class='format'><small>potential values:[Ignore, Placed Calls, Received Calls, Missed Calls, Unknown]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callhistory_answered_elsewhere' colspan='4'><small>Where to store callinfo for calls answered on a remote device. Options: Ignore, Missed Calls (or Placed Calls, Received Calls which are less usefull).<br></small></td>
</tr>
<tr class=option_row id='amaflags'>
<td class='name'>amaflags</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='amaflags' colspan='4'><small>Sets the default AMA flag code stored in the CDR record.<br></small></td>
</tr>
<tr class=option_row id='protocolversion'>
<td class='name'>protocolversion</td><td class='default_value'>20</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='protocolversion' colspan='4'><small>(OBSOLETE) skinny version protocol..<br></small></td>
</tr>
<tr class=option_row id='callanswerorder'>
<td class='name'>callanswerorder</td><td class='default_value'>oldestfirst</td>
<td class='format'><small>potential values:[OldestFirst, LastFirst]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callanswerorder' colspan='4'><small>oldestfirst or lastestfirst.<br></small></td>
</tr>
<tr class=option_row id='regcontext'>
<td class='name'>regcontext</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='regcontext' colspan='4'><small>SCCP Lines will we added to this context in asterisk for Dundi lookup purposes..<br>Do not set to an already created/used context. The context will be autocreated. You can share the sip/iax regcontext if you like..<br></small></td>
</tr>
<tr class=option_row id='devicetable'>
<td class='name'>devicetable</td><td class='default_value'>sccpdevice</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='devicetable' colspan='4'><small>datebasetable for devices.<br></small></td>
</tr>
<tr class=option_row id='linetable'>
<td class='name'>linetable</td><td class='default_value'>sccpline</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='linetable' colspan='4'><small>datebasetable for lines.<br></small></td>
</tr>
<tr class=option_row id='meetme'>
<td class='name'>meetme</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetme' colspan='4'><small>enable/disable conferencing via meetme (on/off), make sure you have one of the meetme apps mentioned below activated in module.conf.<br>when switching meetme=on it will search for the first of these three possible meetme applications and set these defaults.<br> - {'MeetMe', 'qd'},.<br> - {'ConfBridge', 'Mac'},.<br> - {'Konference', 'MTV'}.<br></small></td>
</tr>
<tr class=option_row id='meetmeopts'>
<td class='name'>meetmeopts</td><td class='default_value'>qxd</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetmeopts' colspan='4'><small>options to send the meetme application, defaults are dependent on meetme app see the list above.<br>Other options (app_meetme: A,a,b,c,C,d,D,E,e,F,i,I,l,L,m,M,o,p,P,q,r,s,S,t,T,w,x,X,1) see meetme specific documentation.<br></small></td>
</tr>
<tr class=option_row id='jbenable'>
<td class='name'>jbenable</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jbenable' colspan='4'><small>Enables the use of a jitterbuffer on the receiving side of a sccp channel..<br>An enabled jitterbuffer will be used only if the sending side can create and the receiving side can not accept jitter..<br>The sccp channel can accept jitter, thus a jitterbuffer on the receive sccp side will beused only if it is forced and enabled..<br></small></td>
</tr>
<tr class=option_row id='phonecodepage'>
<td class='name'>phonecodepage</td><td class='default_value'>ISO8859-1</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='phonecodepage' colspan='4'><small>Translation codepage for old phones, used to convert labels/buttonnames/descriptions from UTF-8 to this codepage, on pre-java phones. DEFAULT:ISO8859-1.<br></small></td>
</tr>
<tr class=option_row id='jbforce'>
<td class='name'>jbforce</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jbforce' colspan='4'><small>Forces the use of a jitterbuffer on the receive side of a sccp channel. Setting this to yes, will disable direcrtp.<br></small></td>
</tr>
<tr class=option_row id='jblog'>
<td class='name'>jblog</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jblog' colspan='4'><small>Enables jitterbuffer frame logging..<br></small></td>
</tr>
<tr class=option_row id='jbmaxsize'>
<td class='name'>jbmaxsize</td><td class='default_value'>200</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jbmaxsize' colspan='4'><small>Max length of the jitterbuffer in milliseconds..<br></small></td>
</tr>
<tr class=option_row id='jbresyncthreshold'>
<td class='name'>jbresyncthreshold</td><td class='default_value'>1000</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jbresyncthreshold' colspan='4'><small>Jump in the frame timestamps over which the jitterbuffer is.<br>resynchronized. Useful to improve the quality of the voice, with.<br>big jumps in/broken timestamps, usually sent from exotic devices.<br>and programs..<br></small></td>
</tr>
<tr class=option_row id='jbimpl'>
<td class='name'>jbimpl</td><td class='default_value'>fixed</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='jbimpl' colspan='4'><small>Jitterbuffer implementation, used on the receiving side of a.<br>sccp channel. Two implementations are currently available.<br>- 'fixed' (with size always equals to jbmaxsize).<br>- 'adaptive' (with variable size, actually the new jb of IAX2)..<br></small></td>
</tr>
<tr class=option_row id='hotline_enabled'>
<td class='name'>hotline_enabled</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='hotline_enabled' colspan='4'><small>Setting the hotline Feature on a device, will make it connect to a predefined extension as soon as the Receiver.<br>is picked up or the 'New Call' Button is pressed. No number has to be given. This works even on devices which.<br>have no entry in the config file or realtime database..<br>The hotline function can be used in different circumstances, for example at a door, where you want people to be.<br>able to only call one number, or for unprovisioned phones to only be able to call the helpdesk to get their phone.<br>set up. If hotline_enabled = yes, any device which is not included in the configuration explicitly will be allowed.<br>to registered as a guest device. All such devices will register on a single shared line called 'hotline'..<br></small></td>
</tr>
<tr class=option_row id='hotline_extension'>
<td class='name'>hotline_extension</td><td class='default_value'>111</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='hotline_extension' colspan='4'><small>Extension automatically dialed when going offhook with this device (adhoc/plar).<br></small></td>
</tr>
<tr class=option_row id='hotline_context'>
<td class='name'>hotline_context</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='hotline_context' colspan='4'><small>Context use whe dialing the hotline_extension.<br></small></td>
</tr>
<tr class=option_row id='hotline_label'>
<td class='name'>hotline_label</td><td class='default_value'>hotline</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='hotline_label' colspan='4'><small>Label on the display for this hotline.<br></small></td>
</tr>
<tr class=option_row id='fallback'>
<td class='name'>fallback</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='fallback' colspan='4'><small>Immediately fallback to primary/master server when it becomes available (master/slave asterisk cluster) (TokenRequest).<br>Possible values are: true/false/odd/even/script..<br>active/passive cluster: true on active/false on passive.<br>active/active cluster: even on active1/off on active2.<br>more complex cluster: use script. It will be called with three arguments, namely mac-address, ip-address, devicetype..<br>                      and it should return 'ACK' (without the quotes) to acknowledge the token, or a value for the number of seconds to backoff and try again..<br>Value can be changed online via CLI/AMI command 'sccp set fallback true/false/odd/even/script'.<br></small></td>
</tr>
<tr class=option_row id='backoff_time'>
<td class='name'>backoff_time</td><td class='default_value'>60</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='backoff_time' colspan='4'><small>Time to wait before re-asking to fallback to primary server (Token Reject Backoff Time).<br></small></td>
</tr>
<tr class=option_row id='server_priority'>
<td class='name'>server_priority</td><td class='default_value'>1</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='server_priority' colspan='4'><small>Server Priority for fallback: 1=Primary, 2=Secondary, 3=Tertiary etc.<br>For active-active (fallback=odd/even) use 1 for both.<br></small></td>
</tr>
</table><br>

**[device] section**

<table>
<tr><td><b>parameter</b></td><td><b>default</b></td><td><b>format</b></td><td><b>required</b></td><td><b>status</b></td></tr>
<tr><td></td><td colspan='4'><b>description</b></td></tr>
<tr class=option_row id='name'>
<td class='name'>name</td><td class='default_value'>""</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='name' colspan='4'><small>device name.<br></small></td>
</tr>
<tr class=option_row id='device'>
<td class='name'>device</td><td class='default_value'>""</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='device' colspan='4'><small>device type.<br></small></td>
</tr>
<tr class=option_row id='devicetype'>
<td class='name'>devicetype</td><td class='default_value'>""</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='devicetype' colspan='4'><small>device type.<br></small></td>
</tr>
<tr class=option_row id='type'>
<td class='name'>type</td><td class='default_value'>device</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='type' colspan='4'><small>used for device templates, value will be inherited..<br></small></td>
</tr>
<tr class=option_row id='description'>
<td class='name'>description</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='description' colspan='4'><small>device description.<br></small></td>
</tr>
<tr class=option_row id='keepalive'>
<td class='name'>keepalive</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='keepalive' colspan='4'><small>set keepalive to 60.<br></small></td>
</tr>
<tr class=option_row id='tzoffset'>
<td class='name'>tzoffset</td><td class='default_value'>0</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='tzoffset' colspan='4'><small>time zone offset.<br></small></td>
</tr>
<tr class=option_row id='disallow'>
<td class='name'>disallow</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>(DEPRECATED) Same as entry in [general] section. Replace by setting codec preferences per line instead..<br></small></td>
<tr class=option_row id='allow'>
<td class='name'>allow</td><td class='default_value'>(null)</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>(DEPRECATED) Same as entry in [general] section. Replace by setting codec preferences per line instead..<br></small></td>
</tr>
<tr class=option_row id='transfer'>
<td class='name'>transfer</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='transfer' colspan='4'><small>enable or disable the transfer capability. It does remove the transfer softkey.<br></small></td>
</tr>
<tr class=option_row id='park'>
<td class='name'>park</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='park' colspan='4'><small>take a look to the compile how-to. Park stuff is not compiled by default..<br></small></td>
</tr>
<tr class=option_row id='cfwdall'>
<td class='name'>cfwdall</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdall' colspan='4'><small>activate the call forward stuff and soft keys.<br></small></td>
</tr>
<tr class=option_row id='cfwdbusy'>
<td class='name'>cfwdbusy</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdbusy' colspan='4'><small>allow call forward when line is busy.<br></small></td>
</tr>
<tr class=option_row id='cfwdnoanswer'>
<td class='name'>cfwdnoanswer</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cfwdnoanswer' colspan='4'><small>allow call forward when line if not being answered.<br></small></td>
</tr>
<tr class=option_row id='dndFeature'>
<td class='name'>dndFeature</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dndFeature' colspan='4'><small>allow usage do not disturb button.<br></small></td>
</tr>
<tr class=option_row id='dnd'>
<td class='name'>dnd</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Off, Reject, Silent, User]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dnd' colspan='4'><small>allow setting dnd action for this device. Valid values are 'off', 'reject' (busy signal), 'silent' (ringer = silent) or 'user' (not used at the moment). . The value 'on' has been made obsolete in favor of 'reject'.<br></small></td>
</tr>
<tr class=option_row id='dtmfmode'>
<td class='name'>dtmfmode</td><td class='default_value'>""</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dtmfmode' colspan='4'><small>(OBSOLETE) (don't use)..<br></small></td>
</tr>
<tr class=option_row id='force_dtmfmode'>
<td class='name'>force_dtmfmode</td><td class='default_value'>auto</td>
<td class='format'><small>potential values:[AUTO, RFC2833, SKINNY]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='force_dtmfmode' colspan='4'><small>auto, skinny or rfc2833. Some phone models with bad firmware do send dtmf in a messed up order and need to be forced to skinny mode..<br></small></td>
</tr>
<tr class=option_row id='deny'>
<td class='name'>deny</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='deny|permit' colspan='4'><small>Same as entry in [general] section.<br>This device can register only using this ip address.<br></small></td>
<tr class=option_row id='permit'>
<td class='name'>permit</td><td class='default_value'>(null)</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='deny|permit' colspan='4'><small>Same as entry in [general] section.<br>This device can register only using this ip address.<br></small></td>
</tr>
<tr class=option_row id='audio_tos'>
<td class='name'>audio_tos</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='audio_tos' colspan='4'><small>sets the audio/rtp packets Type of Service (TOS) (defaults to 0xb8 = 10111000 = 184 = DSCP:101110 = EF)..<br>Others possible values : 0x??, lowdelay, throughput, reliability, mincost(solaris), none..<br></small></td>
</tr>
<tr class=option_row id='audio_cos'>
<td class='name'>audio_cos</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='audio_cos' colspan='4'><small>sets the audio/rtp packets Class of Service (COS).<br></small></td>
</tr>
<tr class=option_row id='video_tos'>
<td class='name'>video_tos</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='video_tos' colspan='4'><small>sets the video/rtp packets Type of Service (TOS) (defaults to 0x88 = 10001000 = 136 = DSCP:100010 = AF41)..<br></small></td>
</tr>
<tr class=option_row id='video_cos'>
<td class='name'>video_cos</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='video_cos' colspan='4'><small>sets the video/rtp packets Class of Service (COS)..<br></small></td>
</tr>
<tr class=option_row id='trustphoneip'>
<td class='name'>trustphoneip</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='trustphoneip' colspan='4'><small>(OBSOLETE) The phone has a ip address. It could be private, so if the phone is behind NAT.<br>we don't have to trust the phone ip address, but the ip address of the connection..<br></small></td>
</tr>
<tr class=option_row id='nat'>
<td class='name'>nat</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Auto, Off, (Auto)Off, On, (Auto)On]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='nat' colspan='4'><small>Device NAT support. Currently nat is automatically detected in most cases..<br></small></td>
</tr>
<tr class=option_row id='directrtp'>
<td class='name'>directrtp</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directrtp' colspan='4'><small>This option allow devices to do direct RTP sessions..<br></small></td>
</tr>
<tr class=option_row id='earlyrtp'>
<td class='name'>earlyrtp</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Immediate, OffHook, Dialing, Ringout, Progress, None]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='earlyrtp' colspan='4'><small>valid options: none, offhook, immediate, dial, ringout and progress..<br>The audio stream will be open in the 'progress' state by default. Immediate forces overlap dialing..<br></small></td>
</tr>
<tr class=option_row id='private'>
<td class='name'>private</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='private' colspan='4'><small>permit the private function softkey for this device.<br></small></td>
</tr>
<tr class=option_row id='privacy'>
<td class='name'>privacy</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='privacy' colspan='4'><small>full = disable hints notification on devices, on = hints showed depending on privacy key, off = hints always showed.<br></small></td>
</tr>
<tr class=option_row id='mwilamp'>
<td class='name'>mwilamp</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Off, On, Wink, Flash, Blink, Hold, Ring, Custom1, Custom2]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='mwilamp' colspan='4'><small>Set the MWI lamp style when MWI active to on, off, wink, flash or blink.<br></small></td>
</tr>
<tr class=option_row id='mwioncall'>
<td class='name'>mwioncall</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='mwioncall' colspan='4'><small>Set the MWI on call..<br></small></td>
</tr>
<tr class=option_row id='meetme'>
<td class='name'>meetme</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetme' colspan='4'><small>enable/disable conferencing via app_meetme (on/off).<br></small></td>
</tr>
<tr class=option_row id='meetmeopts'>
<td class='name'>meetmeopts</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetmeopts' colspan='4'><small>options to send the app_meetme application (default 'qd' = quiet,dynamic pin).<br>Other options (A,a,b,c,C,d,D,E,e,F,i,I,l,L,m,M,o,p,P,q,r,s,S,t,T,w,x,X,1) see app_meetme documentation.<br></small></td>
</tr>
<tr class=option_row id='softkeyset'>
<td class='name'>softkeyset</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='softkeyset' colspan='4'><small>use specified softkeyset with name 'default'.<br></small></td>
</tr>
<tr class=option_row id='useRedialMenu'>
<td class='name'>useRedialMenu</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='useRedialMenu' colspan='4'><small>show redial phone book list instead of dialing the last number (adv_feature). Requires a Phone Service block in SEP....cnf.xml to work correct on Java phones (See conf/tftp/SEP example files).<br></small></td>
</tr>
<tr class=option_row id='directed_pickup'>
<td class='name'>directed_pickup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup' colspan='4'><small>(DEPRECATED) enable/disable Pickup button to do directed pickup from a specific extension. (Deprecated: use line->directed_pickup instead)..<br></small></td>
</tr>
<tr class=option_row id='directed_pickup_context'>
<td class='name'>directed_pickup_context</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup_context' colspan='4'><small>(DEPRECATED) context where direct pickup search for extensions. If not set, current context will be use. (Deprecated: use line->directed_pickup_context instead)..<br></small></td>
</tr>
<tr class=option_row id='directed_pickup_modeanswer'>
<td class='name'>directed_pickup_modeanswer</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>deprecated</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup_modeanswer' colspan='4'><small>(DEPRECATED) Automatically Answer when using Directed Pickup. (default=on) (Deprecated: use line->pickup_modeanswer instead)..<br></small></td>
</tr>
<tr class=option_row id='callhistory_answered_elsewhere'>
<td class='name'>callhistory_answered_elsewhere</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Ignore, Placed Calls, Received Calls, Missed Calls, Unknown]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callhistory_answered_elsewhere' colspan='4'><small>Where to store callinfo for calls answered on a remote device. Options: Options: Ignore, Missed Calls (or Placed Calls, Received Calls which are less usefull).<br></small></td>
</tr>
<tr class=option_row id='monitor'>
<td class='name'>monitor</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
</tr>
<tr class=option_row id='allowoverlap'>
<td class='name'>allowoverlap</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='allowoverlap' colspan='4'><small>Allow for Overlap dialing (Continue dialing after the first part of the number has already been send to the pstn).<br></small></td>
</tr>
<tr class=option_row id='setvar'>
<td class='name'>setvar</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='setvar' colspan='4'><small>extra variables to be set on line initialization multiple entries possible (for example the sip number to use when dialing outside).<br>format setvar=param=value, for example setvar=sipno=12345678.<br></small></td>
</tr>
<tr class=option_row id='permithost'>
<td class='name'>permithost</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='permithost' colspan='4'><small>permit/deny but by resolved hostname.<br></small></td>
</tr>
<tr class=option_row id='addon'>
<td class='name'>addon</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='addon' colspan='4'><small>One of 7914, 7915, 7916.<br></small></td>
</tr>
<tr class=option_row id='button'>
<td class='name'>button</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='button' colspan='4'><small>Buttons come in the following flavours (empty, line, speeddial, service, feature)..<br>Examples (read the documentation for more examples/combinations):.<br> - button = line,1234.<br> - button = line,1234,default.<br> - button = empty.<br> - button = line,98099@11:Phone1.<br> - button = line,98099@12:Phone2@ButtonLabel!silent            ; append cidnum:'12' and cidname:'Phone2' to line-ci with label 'ButtonLabel', don't ring when dialed directly.<br> - button = line,98099@+12:Phone2@ButtonLabel!silent           ; same as the previous line.<br> - button = line,98099@=12:Phone2!silent                       ; overwrite line-cid instead of appending.<br> - button = speeddial,Phone 2 Line 1, 98021, 98021@hints.<br> - button = feature,cfwdall,1234.<br> - button = feature,PDefault,ParkingLot,default                ; feature, name, feature_type, parkinglotContext[,RetrieveSingle].<br> - button = feature,PDefault,ParkingLot,default,RetrieveSingle ; feature, name, feature_type, parkinglotContext[,RetrieveSinglen].<br></small></td>
</tr>
<tr class=option_row id='allowRinginNotification'>
<td class='name'>allowRinginNotification</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='allowRinginNotification' colspan='4'><small>allow ringin notification for hinted extensions. experimental configuration param that may be removed in further version.<br></small></td>
</tr>
<tr class=option_row id='conf_allow'>
<td class='name'>conf_allow</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_allow' colspan='4'><small>Allow the use of conference.<br></small></td>
</tr>
<tr class=option_row id='conf_music_on_hold_class'>
<td class='name'>conf_music_on_hold_class</td><td class='default_value'>default</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_music_on_hold_class' colspan='4'><small>Play music on hold of this class when no moderator is listening on the conference. If set to an empty string, no music on hold will be played..<br></small></td>
</tr>
<tr class=option_row id='conf_play_general_announce'>
<td class='name'>conf_play_general_announce</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_play_general_announce' colspan='4'><small>Playback General Announcements (like: 'You are Entering/Leaving the conference. Not supported on 7936/7937 conference phones.').<br></small></td>
</tr>
<tr class=option_row id='conf_play_part_announce'>
<td class='name'>conf_play_part_announce</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_play_part_announce' colspan='4'><small>Playback Personal/Participant Announcements, (like: 'You have been muted / You have been kicked. '). Not supported on 7936/7937 conference phones..<br></small></td>
</tr>
<tr class=option_row id='conf_mute_on_entry'>
<td class='name'>conf_mute_on_entry</td><td class='default_value'>no</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_mute_on_entry' colspan='4'><small>Mute new participants from the start. Not supported on 7936/7937 conference phones..<br></small></td>
</tr>
<tr class=option_row id='conf_show_conflist'>
<td class='name'>conf_show_conflist</td><td class='default_value'>yes</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conf_show_conflist' colspan='4'><small>Automatically show conference list to the moderator. Not supported on 7936/7937 conference phones..<br></small></td>
</tr>
<tr class=option_row id='phonecodepage'>
<td class='name'>phonecodepage</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='phonecodepage' colspan='4'><small>Translation codepage for old phones, used to convert labels/buttonnames/descriptions from UTF-8 to this codepage, on pre-java phones. DEFAULT:ISO8859-1.<br></small></td>
</tr>
<tr class=option_row id='backgroundImage'>
<td class='name'>backgroundImage</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='backgroundImage' colspan='4'><small>Set the Background Image after device registered. Image must be set as URI to a http served file..<br></small></td>
</tr>
<tr class=option_row id='backgroundThumbnail'>
<td class='name'>backgroundThumbnail</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='backgroundThumbnail' colspan='4'><small>Set the Background Thumbnail after device registered. Thumbnail Image must be set as URI to a http served file. This is required on some of the 89xx series phones..<br></small></td>
</tr>
<tr class=option_row id='ringtone'>
<td class='name'>ringtone</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='ringtone' colspan='4'><small>Set the Ring Tone after device registered. Ring Tone must be set as URI to a http served file..<br></small></td>
</tr>
<tr class=option_row id='imageversion'>
<td class='name'>imageversion</td><td class='default_value'>""</td>
<td class='format'>max length:31</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='imageversion' colspan='4'><small>ImageVersion to be loaded on the device..<br></small></td>
</tr>
</table><br>

**[line] section**

<table>
<tr><td><b>parameter</b></td><td><b>default</b></td><td><b>format</b></td><td><b>required</b></td><td><b>status</b></td></tr>
<tr><td></td><td colspan='4'><b>description</b></td></tr>
<tr class=option_row id='name'>
<td class='name'>name</td><td class='default_value'>""</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='name' colspan='4'><small>line name.<br></small></td>
</tr>
<tr class=option_row id='line'>
<td class='name'>line</td><td class='default_value'>""</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='line' colspan='4'><small>line name.<br></small></td>
</tr>
<tr class=option_row id='type'>
<td class='name'>type</td><td class='default_value'>line</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='type' colspan='4'><small>used for line templates, value will be inherited..<br></small></td>
</tr>
<tr class=option_row id='id'>
<td class='name'>id</td><td class='default_value'>""</td>
<td class='format'>max length:7</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='id' colspan='4'><small>id.<br></small></td>
</tr>
<tr class=option_row id='pin'>
<td class='name'>pin</td><td class='default_value'>""</td>
<td class='format'>max length:7</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='pin' colspan='4'><small>pin.<br></small></td>
</tr>
<tr class=option_row id='label'>
<td class='name'>label</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='label' colspan='4'><small>label.<br></small></td>
</tr>
<tr class=option_row id='description'>
<td class='name'>description</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='description' colspan='4'><small>description.<br></small></td>
</tr>
<tr class=option_row id='context'>
<td class='name'>context</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='context' colspan='4'><small>pbx dialing context.<br></small></td>
</tr>
<tr class=option_row id='cid_name'>
<td class='name'>cid_name</td><td class='default_value'>""</td>
<td class='format'>max length:79</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cid_name' colspan='4'><small>callerid name.<br></small></td>
</tr>
<tr class=option_row id='cid_num'>
<td class='name'>cid_num</td><td class='default_value'>""</td>
<td class='format'>max length:79</td>
<td class='required'>yes</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='cid_num' colspan='4'><small>callerid number.<br></small></td>
</tr>
<tr class=option_row id='defaultSubscriptionId_name'>
<td class='name'>defaultSubscriptionId_name</td><td class='default_value'>""</td>
<td class='format'>max length:79</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='defaultSubscriptionId_name' colspan='4'><small>Name used on a shared line when no name is specified on the line button for the device.<br></small></td>
</tr>
<tr class=option_row id='defaultSubscriptionId_number'>
<td class='name'>defaultSubscriptionId_number</td><td class='default_value'>""</td>
<td class='format'>max length:79</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='defaultSubscriptionId_number' colspan='4'><small>Number used on a shared line when no name is specified on the line button for the device.<br></small></td>
</tr>
<tr class=option_row id='callerid'>
<td class='name'>callerid</td><td class='default_value'>""</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>obsolete</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callerid' colspan='4'><small>(OBSOLETE) callerid param. Use cid_num and cid_name..<br></small></td>
</tr>
<tr class=option_row id='mailbox'>
<td class='name'>mailbox</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='mailbox' colspan='4'><small>Mailbox to store messages in. Format 'mailbox@context' or 'mailbox' when you use 'default' context.<br></small></td>
</tr>
<tr class=option_row id='vmnum'>
<td class='name'>vmnum</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='vmnum' colspan='4'><small>Number to dial to get to the users Mailbox.<br></small></td>
</tr>
<tr class=option_row id='adhocNumber'>
<td class='name'>adhocNumber</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='adhocNumber' colspan='4'><small>Adhoc Number or Private-line automatic ring down (PLAR):.<br>Adhoc/PLAR circuits have statically configured endpoints and do not require the user dialing to connect calls..<br> - The adhocNumber is dialed as soon as the Phone is taken off-hook or when the new-call button is pressed..<br> - The number will not be dialed when choosing a line; so when you choose a line you can enter a number manually..<br></small></td>
</tr>
<tr class=option_row id='meetme'>
<td class='name'>meetme</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetme' colspan='4'><small>enable/disable conferencing via meetme, make sure you have one of the meetme apps mentioned below activated in module.conf..<br>When switching meetme=on it will search for the first of these three possible meetme applications and set these defaults..<br>Meetme=>'qd', ConfBridge=>'Mac', Konference=>'MTV'.<br></small></td>
</tr>
<tr class=option_row id='meetmenum'>
<td class='name'>meetmenum</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetmenum' colspan='4'><small>This extension will receive meetme requests, SCCP_MEETME_ROOM channel variable will.<br>contain the room number dialed into simpleswitch (this parameter is going to be removed)..<br></small></td>
</tr>
<tr class=option_row id='meetmeopts'>
<td class='name'>meetmeopts</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='meetmeopts' colspan='4'><small>options to send the meetme application, defaults are dependent on meetme app see the list above..<br>Other options (app_meetme: A,a,b,c,C,d,D,E,e,F,i,I,l,L,m,M,o,p,P,q,r,s,S,t,T,w,x,X,1) see conferencing app for specific documentation.<br></small></td>
</tr>
<tr class=option_row id='transfer'>
<td class='name'>transfer</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='transfer' colspan='4'><small>per line transfer capability.<br></small></td>
</tr>
<tr class=option_row id='incominglimit'>
<td class='name'>incominglimit</td><td class='default_value'>6</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='incominglimit' colspan='4'><small>allow x number of incoming calls (call waiting).<br></small></td>
</tr>
<tr class=option_row id='echocancel'>
<td class='name'>echocancel</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='echocancel' colspan='4'><small>sets the phone echocancel for this line.<br></small></td>
</tr>
<tr class=option_row id='silencesuppression'>
<td class='name'>silencesuppression</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='silencesuppression' colspan='4'><small>sets the silence suppression for this line.<br></small></td>
</tr>
<tr class=option_row id='language'>
<td class='name'>language</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='language' colspan='4'><small>sets the language setting per line.<br></small></td>
</tr>
<tr class=option_row id='musicclass'>
<td class='name'>musicclass</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='musicclass' colspan='4'><small>sets the music on hold class per line.<br></small></td>
</tr>
<tr class=option_row id='accountcode'>
<td class='name'>accountcode</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='accountcode' colspan='4'><small>accountcode for this line to make billing per call possible.<br></small></td>
</tr>
<tr class=option_row id='amaflags'>
<td class='name'>amaflags</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='amaflags' colspan='4'><small>sets the AMA flags stored in the CDR record for this line.<br></small></td>
</tr>
<tr class=option_row id='callgroup'>
<td class='name'>callgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='callgroup' colspan='4'><small>sets the caller groups this line is a member of.<br></small></td>
</tr>
<tr class=option_row id='pickupgroup'>
<td class='name'>pickupgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='pickupgroup' colspan='4'><small>sets the pickup groups this line is a member of (this phone can pickup calls from remote phones which are in this caller group.<br></small></td>
</tr>
<tr class=option_row id='directed_pickup'>
<td class='name'>directed_pickup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup' colspan='4'><small>enable/disable Pickup button to do directed pickup from a specific extension..<br></small></td>
</tr>
<tr class=option_row id='directed_pickup_context'>
<td class='name'>directed_pickup_context</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='directed_pickup_context' colspan='4'><small>context where direct pickup search for extensions. If not set, current context or this line will be used..<br></small></td>
</tr>
<tr class=option_row id='pickup_modeanswer'>
<td class='name'>pickup_modeanswer</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='pickup_modeanswer' colspan='4'><small>Automatically Answer when using Directed Pickup. (default=on).<br></small></td>
</tr>
<tr class=option_row id='namedcallgroup'>
<td class='name'>namedcallgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='namedcallgroup' colspan='4'><small>sets the named caller groups this line is a member of (ast111).<br></small></td>
</tr>
<tr class=option_row id='namedpickupgroup'>
<td class='name'>namedpickupgroup</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='namedpickupgroup' colspan='4'><small>sets the named pickup groups this line is a member of (this phone can pickup calls from remote phones which are in this caller group (ast111).<br></small></td>
</tr>
<tr class=option_row id='disallow'>
<td class='name'>disallow</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>Same as entry in [general] section.<br></small></td>
<tr class=option_row id='allow'>
<td class='name'>allow</td><td class='default_value'>(null)</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='disallow|allow' colspan='4'><small>Same as entry in [general] section.<br></small></td>
</tr>
<tr class=option_row id='parkinglot'>
<td class='name'>parkinglot</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='parkinglot' colspan='4'><small>parkinglot assigned to this line.<br></small></td>
</tr>
<tr class=option_row id='trnsfvm'>
<td class='name'>trnsfvm</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='trnsfvm' colspan='4'><small>extension to redirect the caller to for voice mail.<br></small></td>
</tr>
<tr class=option_row id='secondary_dialtone_digits'>
<td class='name'>secondary_dialtone_digits</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='secondary_dialtone_digits' colspan='4'><small>digits to indicate an external line to user (secondary dialtone) (max 9 digits).<br></small></td>
</tr>
<tr class=option_row id='secondary_dialtone_tone'>
<td class='name'>secondary_dialtone_tone</td><td class='default_value'>Outside Dial Tone</td>
<td class='format'><small>potential values:[Silence, DTMF 1, DTMF 2, DTMF 3, DTMF 4, DTMF 5, DTMF 6, DTMF 7, DTMF 8, DTMF 9, DTMF 0, DTMF Star, DTMF Pound, DTMF A, DTMF B, DTMF C, DTMF D, Inside Dial Tone, Outside Dial Tone, Line Busy Tone, Alerting Tone, Reorder Tone, Recorder Warning Tone, Recorder Detected Tone, Reverting Tone, Receiver OffHook Tone, Partial Dial Tone, No Such Number Tone, Busy Verification Tone, Call Waiting Tone, Confirmation Tone, Camp On Indication Tone, Recall Dial Tone, Zip Zip, Zip, Beep Bonk, Music Tone, Hold Tone, Test Tone, DT Monitor Warning Tone, Add Call Waiting, Priority Call Wait, Recall Dial, Barg In, Distinct Alert, Priority Alert, Reminder Ring, Precedence RingBank, Pre-EmptionTone, MF1, MF2, MF3, MF4, MF5, MF6, MF7, MF8, MF9, MF0, MFKP1, MFST, MFKP2, MFSTP, MFST3P, MILLIWATT, MILLIWATT TEST, HIGH TONE, FLASH OVERRIDE, FLASH, PRIORITY, IMMEDIATE, PRE-AMP WARN, 2105 HZ, 2600 HZ, 440 HZ, 300 HZ, MLPP Pala, MLPP Ica, MLPP Vca, MLPP Bpa, MLPP Bnea, MLPP Upa, No Tone, Meetme Greeting Tone, Meetme Number Invalid Tone, Meetme Number Failed Tone, Meetme Enter Pin Tone, Meetme Invalid Pin Tone, Meetme Failed Pin Tone, Meetme CFB Failed Tone, Meetme Enter Access Code Tone, Meetme Access Code Invalid Tone, Meetme Access Code Failed Tone]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='secondary_dialtone_tone' colspan='4'><small>outside dialtone frequency.<br></small></td>
</tr>
<tr class=option_row id='setvar'>
<td class='name'>setvar</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='setvar' colspan='4'><small>extra variables to be set on line initialization multiple entries possible (for example the sip number to use when dialing outside).<br>format setvar=param=value, for example setvar=sipno=12345678.<br></small></td>
</tr>
<tr class=option_row id='dnd'>
<td class='name'>dnd</td><td class='default_value'>""</td>
<td class='format'><small>potential values:[Off, Reject, Silent, User]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='dnd' colspan='4'><small>allow setting dnd action for this line. Valid values are 'off', 'reject' (busy signal), 'silent' (ringer = silent) or 'user' (not used at the moment). . The value 'on' has been made obsolete in favor of 'reject'.<br></small></td>
</tr>
<tr class=option_row id='regexten'>
<td class='name'>regexten</td><td class='default_value'>""</td>
<td class='format'>-</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='regexten' colspan='4'><small>SCCP Lines will we added to the regcontext with this number for Dundi look up purpose.<br></small></td>
</tr>
<tr class=option_row id='videomode'>
<td class='name'>videomode</td><td class='default_value'>auto</td>
<td class='format'><small>potential values:[Off, User, Auto]</small></td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='videomode' colspan='4'><small>Automatic or Manual video mode. Valid values are 'auto', 'user' or 'off'. When set to 'auto', video will automatically start if both parties have a compatible code enabled. In 'user' mode the user needs to press the vidmode softkey before video will be tried. Default:'auto'..<br>Note: On the 8945 phones you need to go to Settings->Preferences->CameraSettings and set 'Auto Transmit Video' to 'Off'.<br></small></td>
</tr>
</table><br>

**[softkey] section**

<table>
<tr><td><b>parameter</b></td><td><b>default</b></td><td><b>format</b></td><td><b>required</b></td><td><b>status</b></td></tr>
<tr><td></td><td colspan='4'><b>description</b></td></tr>
<tr class=option_row id='type'>
<td class='name'>type</td><td class='default_value'>softkeyset</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='type' colspan='4'><small>This should be set to softkeyset.<br></small></td>
</tr>
<tr class=option_row id='name'>
<td class='name'>name</td><td class='default_value'>default</td>
<td class='format'>max length:-1</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='name' colspan='4'><small>softkeyset name.<br></small></td>
</tr>
<tr class=option_row id='onhook'>
<td class='name'>onhook</td><td class='default_value'>redial, newcall, cfwdall, dnd, pickup, gpickup, private</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='onhook' colspan='4'><small>displayed when we are on hook.<br></small></td>
</tr>
<tr class=option_row id='connected'>
<td class='name'>connected</td><td class='default_value'>hold, endcall, park, vidmode, select, cfwdall, cfwdbusy, idivert, monitor</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='connected' colspan='4'><small>displayed when we have a connected call.<br></small></td>
</tr>
<tr class=option_row id='onhold'>
<td class='name'>onhold</td><td class='default_value'>resume, newcall, endcall, transfer, conflist, select, dirtrfr, idivert, meetme</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='onhold' colspan='4'><small>displayed when we have a call on hold.<br></small></td>
</tr>
<tr class=option_row id='ringin'>
<td class='name'>ringin</td><td class='default_value'>answer, endcall, transvm, idivert</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='ringin' colspan='4'><small>displayed when we have an incoming call.<br></small></td>
</tr>
<tr class=option_row id='offhook'>
<td class='name'>offhook</td><td class='default_value'>redial, endcall, private, cfwdall, cfwdbusy, pickup, gpickup, meetme, barge</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='offhook' colspan='4'><small>displayed when the phone is taken off hook.<br></small></td>
</tr>
<tr class=option_row id='conntrans'>
<td class='name'>conntrans</td><td class='default_value'>hold, endcall, transfer, conf, park, select, dirtrfr, monitor, vidmode, meetme, cfwdall, cfwdbusy</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='conntrans' colspan='4'><small>displayed when we are connected and could transfer a call.<br></small></td>
</tr>
<tr class=option_row id='digitsfoll'>
<td class='name'>digitsfoll</td><td class='default_value'>back, endcall, dial</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='digitsfoll' colspan='4'><small>displayed when one or more digits have been entered, more are expected.<br></small></td>
</tr>
<tr class=option_row id='connconf'>
<td class='name'>connconf</td><td class='default_value'>conflist, newcall, endcall, hold, vidmode, monitor</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='connconf' colspan='4'><small>displayed when we are in a conference.<br></small></td>
</tr>
<tr class=option_row id='ringout'>
<td class='name'>ringout</td><td class='default_value'>empty, endcall, transfer</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='ringout' colspan='4'><small>displayed when We are calling someone.<br></small></td>
</tr>
<tr class=option_row id='offhookfeat'>
<td class='name'>offhookfeat</td><td class='default_value'>resume, newcall, endcall</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='offhookfeat' colspan='4'><small>displayed wenn we went offhook using a feature.<br></small></td>
</tr>
<tr class=option_row id='onhint'>
<td class='name'>onhint</td><td class='default_value'>redial, newcall, pickup, gpickup</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='onhint' colspan='4'><small>displayed when a hint is activated.<br></small></td>
</tr>
<tr class=option_row id='onstealable'>
<td class='name'>onstealable</td><td class='default_value'>redial, newcall, barge, intrcpt, cfwdall, pickup, gpickup, dnd</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='onstealable' colspan='4'><small>displayed when there is a call we could steal on one of the neighboring phones.<br></small></td>
</tr>
<tr class=option_row id='holdconf'>
<td class='name'>holdconf</td><td class='default_value'>resume, newcall, endcall, join</td>
<td class='format'>max length:15</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='holdconf' colspan='4'><small>displayed when we are a conference moderator, have the conference on hold and have another active call.<br></small></td>
</tr>
<tr class=option_row id='uriaction'>
<td class='name'>uriaction</td><td class='default_value'>""</td>
<td class='format'>max length:7</td>
<td class='required'>-</td>
<td class='status'>-</td> </tr>
<tr class='descr_row'><td></td>
<td class='description' id='uriaction' colspan='4'><small>softkey uri action to replace default handling. Format: uriaction = softkeyname, uri[,uri...].<br>. URI can be an embedded cisco action (like Key:Service, Play:1041.raw) or a URLIf uri is a url the following parameters will be added to it: devicename, linename, channelname, callid, linkedid, uniqueid, appid, transactionid.<br></small></td>
</tr>
</table><br>
