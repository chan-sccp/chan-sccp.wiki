Reporting Issues/Bugs
=====================
Please do not address the developers directly when asking a general question/raising an issue, but write to everyone on the mailing-list, so that everyone can help out. If everybody writes all the mail addressed to just one the developers, i/we get all the work on my/our plate. Also the other developers, might feel left out/discredited. So just start with "Hi \[Guys/Girls/Everyone/Mailing-list\]" or something like that. Of course when somebody does answer your request, it is of course fine to address them directly.

Please include asterisk version, chan-sccp-b version and revision (and OS/Distribution/etc if relevant), when starting a new mail thread / asking a question / raising an issue. Maybe repeat it in every mail you send to the mailing-list. If your mail client is intelligent enough, you could create a nice little footer for mails to the mailing-list.

When reporting an issue/bug etc, include a specific description of the issue, the exact steps how to reproduce the issue. And also include a bit of logging to point out what might be happening. Only include the relevant portion of the debug logging and not just attach the log file that was in /var/log/asterisk when you ran into the problem. Have a look at "sccp debug" to see which one of the categories fits your issue or might be related. If you just set "sccp debug all", don't expect me/us/anyone to sift through the result. At a later stage we might specify the actual debug parameters we would like to see, if necessary. (Don't include "all", "refcount" or "filelinefunc", only if asked specifically).

When asking questions about config file issues, include an excerpt of the config file (No not the whole file with 1000 phones in it ;-) ).

When asking questions about dialplan issues, include an excerpt of the dial-plan function/macro in question (No not the whole dial-plan). BTW we are not in the habit of fixing general dialplan issues, only if they are related to chan-sccp-b. Meaning something needs to be altered in chan-sccp-b to make it work.

Handling segfaults/coredumps and getting a backtrace:
--------------

 * Before being able to use a core dump file you need to:
    * Make sure you have the asterisk-dbg / asterisk-debuginfo packages install / or if you compiled asterisk manually set DEBUG before compiling.
    * set /etc/asterisk/asterisk.conf:dumpcore=yes, or start asterisk with the "-g" option
    * Make sure you configure chan-sccp-b with --enable-debug and --disable-optimization. Now install a copy of gdb and run
 * Find the core file (/tmp or currentdirectory)
 * Start GDB
    * > gdb asterisk core
 * Once you get to the gdb prompt, enter:
    * > bt
    * >bt all
 * and capture the results from these two commands (Not all the stuff that gdb spits out when starting).

Read more about creating backtraces from asterisk [here](https://wiki.asterisk.org/wiki/display/AST/Getting+a+Backtrace).

When reporting a segfault, follow the reporting and issue/bug guideline and include the steps leading up to the segfault in question.

To Report a Bug you can also use [Github Issues](https://github.com/chan-sccp/chan-sccp/issues) page and file an Issue Report. Please try to include as much information as possible.