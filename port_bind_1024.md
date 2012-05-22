http://yaws.hyber.org/privbind.yaws

E.g. to allow user xxxx to bind to port 80, do the following as root (see man (1) authbind):

    aptitude install authbind (on Debian based linux)
    cd /etc/authbind/byport
    touch 80
    chown xxxx:xxxx 80
    chmod 750 80

Now PROGRAM can bind to port 80 if I start it as user xxxx like so:
$ /usr/bin/authbind PROGRAM
