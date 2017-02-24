These notes will help update the 'stable' compilers on Red Hat and other derived operating systems like CentOS, Scientific Linux etc. (hereafter referred to as CentOS). For CentOS5 this is necessary, for 6+ it may be beneficial (see note below).

Switching to gcc-4.4
-----
CentOS 5 ships with GCC 4.1.x which does not compile chan-sccp-b properly and results in deadlocks, core dumps ect.  Thankfully the yum repos contain GCC 4.4, but it's not an update to the existing GCC, instead it gets installed as gcc44.  Here's instructions to install GCC 4.4 and disable GCC 4.1 as the primary compiler.

~~~~
sudo yum install gcc44 gcc44-c++
sudo echo "CC=/usr/bin/gcc44;CXX=/usr/bin/g++44; export CC CXX" >> /etc/profile
~~~~
close your current terminal and log in again, to reload the profile.

Installing gcc-4.8
-----
If you would like an even more modern compiler on your CentOS you can add Cern's devtools-2 repository to your system and get gcc-4.8.

~~~~
sudo wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
sudo sh -c 'echo "enabled=1" >> /etc/yum.repos.d/devtools-2.repo'
sudo yum install devtoolset-2-gcc devtoolset-2-gcc-c++  devtoolset-2-cpp devtoolset-2-gdb devtoolset-2-runtime devtoolset-2-binutils devtoolset-2-elfutils devtoolset-2-libtsan-devel
grep "export PATH=.*/opt/rh/devtoolset-2/root/usr/bin/" /etc/profile &> /dev/null || sudo echo "export PATH=/opt/rh/devtoolset-2/root/usr/bin/:\$PATH" >> /etc/profile
~~~~
close your current terminal and log in again, to reload the profile.

Some versions (CentOS 6 confirmed) do not have devtoolset-2-cpp and will complain about this, however this does not appear to affect compilation and is not viewed as a concern by the developers.

This setup will allow you to compile chan_sccp with a modern-era compiler. CentOS6+ includes a compiler capable of compiling the code (as of Feb'17 / 4.2.3 release) but this may be beneficial to compile the devel branch from git or troubleshoot issues, as helping the aged (in compiler terms) will not be the developers priority until release time approaches. 

It is not usually necessary to recompile asterisk after updating the compiler, as the module will compile with reference to the current asterisk version's compiler options. However, if you wish to recompile asterisk subsequently you will need libtsan for the compiler (hence it is included as the last option in yum install). If you only want to compile chan_sccp then you can omit the last option.