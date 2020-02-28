Making dialplan changes to support SCCP is no different than making dialplan changes for any other type of phone.  

SCCP can use existing dialplan elements for functions that it needs.  For example, you can use the default diaplan contexts "from-internal" and "from-internal-xfer" in the "sccp.conf" to make chan-sccp-b compatible with the default dialplan delivered with FreePBX based solutions.  Some people advocate "from-internal" (because it is commonly used by other channel drivers), but this includes several macros that are not required for SCCP operation.  The "...-xfer" context works faster and is more likely to be trouble-free.

One important FreePBX specific item is the files that can be modified by hand. When making updates to the dialplans, be sure to use the extensions_custom.conf file.  In a "vanilla" system (like Asterisk or TrixBox) the "normal" place to put custom changes would be extensions.conf or extensions_additional.conf.  Both of these files are maintained through and by FreePBX - changes to them will be overwritten.

An example of an SCCP specific element is the "Under Chin" paging macro for SCCP phones.

<pre>; Underchin paging for SCCP Phones
[macro-underchin-paging-sccp]
exten => s,1(check),ChanIsAvail(SCCP/${ARG1},sj)
exten => s,n,Dial(SCCP/${ARG1}/aa=2wb,5,A(tt-weasels))
exten => s,GoTo(102)
exten => s,check+101,Busy(20)
exten => s,n,Macro(hangupcall,)
</pre>

The things that make this SCCP specific are the ChanIsAvail function and the Dial function.  Everything else is straight dialplan syntax. 

One other important note - if you need to change items that FreePBX automatically includes (e.g., the 's' extension in an "immediate" phone) you may need to modify the extensions_freepbx_override.conf file instead.

