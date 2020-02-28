Maybe have a look at this solution:
[provision_sccp](https://github.com/dkgroot/provision_sccp)

It does not automatically generate cnf.xml files (yet) at the moment, but it does cleanup your tftp/http directories by keeping all the files in separate directories. It might be a good start of a little project to add automated provisioning to. It uses a a little bit of regex to sort out the tftp and http request and redirect them to the appropriate directory.

