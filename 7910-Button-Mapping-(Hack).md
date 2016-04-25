The 7910 family in chan_sccp_b can't currently handle re-mapping any of the buttons, here's a way to get _some_ different functionalities from them.

In sccp_device.c you can find

~~~~~~
case SKINNY_DEVICETYPE_CISCO7910:
 	(btn++)->type = SCCP_BUTTONTYPE_LINE;
	(btn++)->type = SKINNY_BUTTONTYPE_HOLD;
	(btn++)->type = SKINNY_BUTTONTYPE_TRANSFER;
	(btn++)->type = SKINNY_BUTTONTYPE_DISPLAY;
	(btn++)->type = SKINNY_BUTTONTYPE_VOICEMAIL;
	(btn++)->type = SKINNY_BUTTONTYPE_CONFERENCE;
	(btn++)->type = SKINNY_BUTTONTYPE_FORWARDALL;
	(btn++)->type = SCCP_BUTTONTYPE_SPEEDDIAL;
	(btn++)->type = SCCP_BUTTONTYPE_SPEEDDIAL;
	(btn++)->type = SKINNY_BUTTONTYPE_LASTNUMBERREDIAL;
break;
~~~~~~

replace

~~~~~~
(btn++)->type = SKINNY_BUTTONTYPE_CONFERENCE;
~~~~~~

with

~~~~~~
(btn++)->type = SKINNY_BUTTONTYPE_CALLPARK;
~~~~~~

Now your Conf button is really Park.  This is as far as I've taken it, my roll out of 7910's has been stalled lately.  I'm fairly certain most any button can be remapped this way, other then adding more lines or speed dials.