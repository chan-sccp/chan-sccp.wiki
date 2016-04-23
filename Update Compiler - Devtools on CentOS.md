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
If you would like an even more modern compiler on your Centos or Redhat based system you can add Cern's devtools-2 repository to your system and get gcc-4.8.

~~~~
sudo wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
sudo sh -c 'echo "enabled=1" >> /etc/yum.repos.d/devtools-2.repo'
sudo yum install devtoolset-2-gcc devtoolset-2-gcc-c++  devtoolset-2-cpp devtoolset-2-gdb devtoolset-2-runtime devtoolset-2-binutils devtoolset-2-elfutils 
sudo echo "export PATH=/opt/rh/devtoolset-2/root/usr/bin/:$PATH" >> /etc/profile
~~~~
close your current terminal and log in again, to reload the profile