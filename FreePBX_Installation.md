The installation of Chan-SCCP from source has been simplified to the point that the preferred method is always installation from source. Chan-SCCP Versions since 4.1 automatically take into account the various versions of Asterisk and install correctly based on that.

> ***Note: Centos 5 / 6***
> 
> - - - 
> You have to update the compiler suite on your system before compiling chan-sccp-b. Gcc >= 4.4 is required. 
> Follow the instructions on [Update Compiler - Devtools on CentOS](Update Compiler - Devtools on CentOS)
> If you skip this step, you will experience problems with both asterisk as well as chan-sccp-b !

Source Based Installation
-------------------------
The first step in the source install is downloading the source for the latest stable release or from SVN.
Get the tar file or Git files you need and place them in the source directory with the root of the Asterisk source directory.
For most installations, the base directory for installation will be /usr/src. 
Perform the actions below, which download the initial GIT source tree and copying it into the /usr/src directory.

Latest Stable:
~~~~
cd /usr/src
git clone https://github.com/chan-sccp/chan-sccp chan-sccp_master
cd chan-sccp_master
~~~~

or current development (mostly stable):
~~~~
cd /usr/src
git clone https://github.com/chan-sccp/chan-sccp chan-sccp_develop
cd chan-sccp_develop
git checkout develop
~~~~

Other than that, follow the "Quick Installation" instructions below.  You may also want to recompile the Asterisk sources from time to time to make sure that the libraries associated with the Asterisk source are maintained.

Quick Installation
------------------
Installing Chan-SCCP on FreePBX derivative systems is quite simple.  The general instructions are:
- download the source for chan-sccp-b that corresponds to your version of Asterisk, un-tar it, 
- 'cd' into the source directory, then run 'make clean; ./configure; make ; make install'.  
- edit the /etc/asterisk/modules.conf file.  Add 'noload chan_skinny' and 'load chan_sccp'.
- build a sccp.conf config file.
