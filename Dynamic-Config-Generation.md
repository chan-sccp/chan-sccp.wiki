I wrote this script simply so I didn't have to make config files for all our phones :)

The files are available [here](https://github.com/chan-sccp/chan-sccp/wiki/files/dynamicSEPconfig.tar.bz2)

I use hooktftp available [here](https://github.com/tftp-go-team/hooktftp) as a go between TFTP and my web server, I've successfully used Apache2 and lighttpd on the web server side, the script will also take SEP\<MAC> as a command line parameter for shell execution.

First disable whatever your using for a TFTP server.

Download and install hooktftp, add the following hook to the hooktftp.yml config

```
  - type: http
    regexp: ^.*$
    template: http://localhost:6970/$0
```

Extract the script and template files to a directory accessible to your web server, in the above example TFTP is on the document root.  Edit the file `lib/utils.php` and set the dbInit() function with your DB, user/pass and host.  Next you need some way to re-write URLs on the webserver, both Apache and lighttpd have a module called mod_rewrite that will do this.

Apache httpd.conf
```
LoadModule rewrite_module modules/mod_rewrite.so
```

lighttpd modules.conf
Make sure `server.modules` includes
```
  "mod_rewrite",
```

Apache sets up URL re-writing through the .htaccess file, in the directory hooktftp is set to query from create a .htaccess file with the following
```
RewriteEngine on

RewriteRule SEP([^/]+)\.cnf.xml ciscoProvision.php?mac=$1 [NC,L]
```

lighttpd sets up URL re-writing through it's server config file, edit your lighttpd.conf file and add
```
url.rewrite = ( "^/SEP([^?]*)\.cnf.xml" => "/scripts/ciscoProvision.php?mac=$1")
```

Restart your webserver of choice and make sure hooktftp is running.