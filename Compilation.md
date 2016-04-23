Compilation
===========

Compilation related issues.

A1. How to Compile
------------------

*Q*: How to Compile chan_sccp-b

*A*: We are using the standard autoconf/automake principle. This means the only thing you have to do to compile your application is run:

    ./configure
    ./make
    ./make install

To get everything install using the default values. It will try and determine all the relevant dependecies and compile the application. If you need any specific functionality, or need to specify a location of for example your asterisk installatin you can use `./configure --help` to figure out the switches you need. To Read more about using `./configure`, read the INSTALL document in the root of this project directory.

A2. Compilation Errors
----------------------

*Q*: How to solve compilations errors

*A*: First try to work out what ./configure is complaining about, when it is. I normally tries to be as explicit as possible. If you get errors trying to start configure, first try to resolve it using `./reconf`, it will try and build a new configure application for your machine (autoconf, automake and m4 are required).

If nothing helps, send a message to our bug page via http://sourceforge.net/tracker/?group_id=186378&amp;atid=917045. Please include `config.log` when sending a bug about configure/make

*Q*: How to solve compilations errors

*A*: First try to work out what `./configure` is complaining about, when it is. I normally tries to be as explicit as possible. If you get errors trying to start configure, first try to resolve it.
