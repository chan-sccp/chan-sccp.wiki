We have added new dialplan function SCCPDEVICE, SCCPLINE and SCCPCHANNEL to provide the ability to ask information about sccp device, sccp lines and sccp channels.

Previous dialplan functions SCCPSetCalledParty, SCCPSetMessage remain the same. SCCPSetCodec is now deprecated and should not be used anymore.

SCCPDEVICE
----------
Usage: SCCPDEVICE(\[deviceId|current\],\[option\]);

the first param can be either "current" or a device ID like "SEP????????????"

the second param defines the information to be retrieved and can be on of these: ip, id, status, description, config_type, skinny_type, tz_offset, image_version, accessory_status, registration_state codecs, state, lines_registered, lines_count, last_number, capability, early_rtp, channel_count, supported_protocol_version used_protocol_version, mwi_light, dynamic|realtime, active_channel, transfer_channel, conference_channel, current_line button_config, pending_update, pending_delete, chanvar[varname], codec[codecname]

Within the dialplan you can use the function SCCPDEVICE to retrieve information about an SCCP Device like this:

<pre>
Set(my_ip=${SCCPDEVICE(current,ip)});
Set(my_id=${SCCPDEVICE(current,id)});
Set(my_codecs=${SCCPDEVICE(current,codecs)});
Set(my_codec_g792=${SCCPDEVICE(current,codec[g792])});
Set(my_button_config=${SCCPDEVICE(current,button_config)});
Set(other_button_config=${SCCPDEVICE(SEP001122334455,button_config)});
</pre>

to put the information of a/the device in a dialplan variable.

You can also use the Asterisk Hash Functionality to retrieve multiple keys in one call to SCCPDevice(), like this:
<pre>
Set(HASH(_SCCP_DEVICE)=${SCCPDEVICE(current,id,description,ip,button_config,codecs,codec[2])});
Noop(Keys: ${HASHKEYS(SCCP_DEVICE)});
Noop(Id: ${HASH(SCCP_DEVICE,id)});
Noop(Desc: ${HASH(SCCP_DEVICE,description)});
Noop(Ip: ${HASH(SCCP_DEVICE,ip)});
Noop(button_config: ${HASH(SCCP_DEVICE,button_config)});
Noop(codecs: ${HASH(SCCP_DEVICE,codecs)});
Noop(codec[2]: ${HASH(SCCP_DEVICE,codec[2])});
</pre>

SCCPLINE
--------
Usage: SCCPLINE(\[current|parent|linename\],\[option\]);

the first param can be either "current", "parent" or a line name assigned to the line. "parent" refers to the line who forwarded the call to you and is only filled if this channel has been forwarded.

the second param defines the information to be retrieved and can be on of these: id, name, description, label, vmnum, trnsfvm, meetme, meetmenum, meetmeopts, context, language, accountcode, musicclass, amaflags, callgroup, pickupgroup, cid_name, cid_num, incoming_limit, channel_count, dynamic|realtime, pending_delete, pending_update, regexten, regcontext, adhoc_number, newmsgs, oldmsgs, num_lines, lines, chanvar[varname]

Within the dialplan you can use the function SCCPLINE to retrieve information about an SCCP Line like this:

<pre>
Set(my_line_name=${SCCPDEVICE(current,name)});
Set(my_line_descr=${SCCPLINE(current,description)});
Set(my_line_devices=${SCCPLINE(current,devices)});
Set(parent_line_id=${SCCPLINE(parent,id)});
Set(other_line_id=${SCCPLINE(98011,id)});
Set(other_line_devices=${SCCPLINE(98011,devices)});
</pre>

to put the information of a/the line in a dialplan variable.

You can also use the Asterisk Hash Functionality to retrieve multiple keys in one call to SCCPLine(), see [above](#sccpdevice) for an example.

SCCPCHANNEL
-----------
Usage: SCCPCHANNEL(\[current|callid\],\[option\]);

the first param can be either "current" or a callid assigned to the channel.

the second param defines the information to be retrieved and can be on of these: callid, format, isCodecFix, codecs, capability, calledPartyName, calledPartyNumber, callingPartyName, callingPartyNumber originalCallingPartyName, originalCallingPartyNumber, originalCalledPartyName, originalCalledPartyNumber, lastRedirectingPartyName lastRedirectingPartyNumber, cgpnVoiceMailbox, cdpnVoiceMailbox, originalCdpnVoiceMailbox, lastRedirectingVoiceMailbox, passthrupartyid, state, previous_state, calltype, ringtype, dialed_number, device, line, answered_elsewhere, privacy, monitorEnabled, parent

De carefull with SCCPCHANNEL, When calling this you must provide a valid SCCP Channel. So check if the channel is of type SCCP before calling this function !

Within the dialplan you can use the function SCCPCHANNEL to retrieve information about an SCCP channel like this:

<pre>
Set(my_channel_callid=${SCCPCHANNEL(current,callid)});
Set(my_channel_device=${SCCPCHANNEL(current,device)});
Set(my_channel_line=${SCCPCHANNEL(current,line)});
Set(my_channel_capability=${SCCPCHANNEL(current,capability)});
Set(my_channel_called=${SCCPCHANNEL(current,calledPartyName)});
Set(my_channel_calling=${SCCPCHANNEL(current,callingPartyName)});
Set(my_channel_state=${SCCPCHANNEL(current,state)});
Set(my_channel_calltype=${SCCPCHANNEL(current,calltype)});
Set(my_channel_dialed_number=${SCCPCHANNEL(current,dialed_number)});
Set(other_channel_dialed_number=${SCCPCHANNEL(4,dialed_number)});
</pre>

to put the information of the/a channel in a dialplan variable.

You can also use the Asterisk Hash Functionality to retrieve multiple keys in one call to SCCPLine(), see [above](#sccpdevice) for an example.

SCCPSetCalledParty
------------------
Usage: SCCPSetCalledParty("Name" <ext>)

Sets the name and number of the called party for use with chan_sccp.

SCCPSetMessage
--------------
Usage: SCCPSetMessage("Message"\[,timeout\])

Send a Message to the Calling Device (and remove after timeout, if timeout is omitted will stay until next/empty message).

SCCPSetCodec
------------
Is now deprecated. Please use asterisk's 'Set(CHANNEL(codec)=%s)' instead.

Also See: [[Dialplan]]