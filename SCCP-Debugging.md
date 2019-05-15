## Abstract
In some cases, you will have to enable debugging options. Maybe because to analyze a certain behavior of your system or for the submission of a new issue, etc.

Chan-SCCP can become quite talkative and the debug output can help you pin-point a configuration issue or a bug, help you to resolve the problem, or, in case of submitting an issue, helping developer team to perfectly understand what's going on. Most of the time, a mere description of the problem is not enough and you will have to post some debug output.

The debug can be configured to show the relevant information, depending on what is going on and what objective is.

## Enabling Debug output
Two ways allow you to enable debug:
1. In your _/etc/asterisk/sccp.conf_ file, in the _general_ section, just add `debug= keyword1, keyword2, etc.`, where _keywordX_ is an accepted debug keyword (see list below).

    _Hint: When analyzing `sccp reload` issues, it is most helpful to put the new debug settings at the top of the [general] section so that it will be reloaded first._
2. In the Asterisk CLI, by issuing the command `sccp debug keyword1, keyword2, etc.`, where _keywordX_ is an accepted debug keyword.

    _Hint: To reset the current debug values and set a number of new keywords, you can start with `sccp debug none` before setting `sccp debug keyword1, keyword2, etc` ._

## Debug keywords
You can use **one or more** of the debug keywords below:

keyword|description
------ | -------
all|all debug levels
none|all debug levels
core|core debug level
hint|hint debug level
rtp|rtp debug level
device|device debug level
line|line debug level
action|action debug level
channel|channel debug level
cli|cli debug level
config|config debug level
feature|feature debug level
feature_button|feature_button debug level
softkey|softkey debug level
indicate|indicate debug level
pbx|pbx debug level
socket|socket debug level
mwi|mwi debug level
event|event debug level
conference|conference debug level
buttontemplate|buttontemplate debug level
speeddial|speeddial debug level
codec|codec debug level
realtime|realtime debug level
callinfo|callinfo debug level
refcount|refcount lock debug level
message|message debug level
parkinglot|parkinglot debug level
newcode|newcode debug level
threadpool|threadpool debug level
filelinefunc|add line/file/function to debug output
high|high debug level

## Use of the keywords
First of all, please take in account that using `sccp debug all` output on a github will be dismissed by the developers. If you are not sure about what debug level to set, please ask or guess, just dumping `all` in an issue is somewhat useless.

Most of the time, you will have to use _core_ keyword. Then you will need to choose appropriate keywords in the context you are debugging your system.

## Translating Issues to required debug levels:

issue                                | debug level
------------------------------------ | -------
trouble with connecting devices      | `sccp debug core, device, realtime, session, high`
trouble with calls                   | `sccp debug core, pbx, device, line channel`
audio problems                       | `sccp debug core, pbx, channel, rtp, codec`
analyzing config parsing             | `sccp debug core, config, high`
trouble with sofkeys/buttons/speeddials | `sccp debug core, config, device, speeddial, softkey, feature, feature_button, button_template`
hint issues                          | `sccp debug core, device, hint, line`
dialplan and indications             | `sccp debug core, channel, indicate`
I don't want any debug output        | `sccp debug none`
Remove one/more debug categories     | `sccp debug no device hint line`
developers like to see file/line/func information | just add `sccp debug filelinefunc`

most should be somewhat self explanatory we hope/think... 

The combinations are endless. If you are submitting an issue, developer team may ask you for a certain debug level. Please issue the debug command they indicate. It will be needed in order to help you. Please remember developers are volunteers and working in their free time, the more complete and accurate your issue report is, the easier it is for them to be able to help you quickly. Help them, help you.

# Debug number (Inside info)
When you issue a debug command, a unique number will be returned. This number can also be used to enable debug with a predefined combination of keywords.

## For example:
If your default debugging mode is _none_, and you want to set it to _core, softkey, action_, you can type:

`sccp debug core, softkey, action`

The CLI will output:

`SCCP new debug status: (0 -> 2081) core,action,softkey`

You can use directly this number to enable debugging with this specific keyword combination.

## For example:
Issuing `sccp debug 2081` will enable debugging the same options as above:

# Posting the log publicly on GitHub

Please remember when you post debug output, there can be some private data in it (like usernames, phone numbers, etc). You can hide this information using the text editor of you choice and replacing private data by `~~~~~`.

_Hint: When posting logs, it can be also useful to post the debug level at first. Then, if it is not exactly correct, the developer team will be able to ask you quickly to enable another debug level and editing your post with a new debug log._