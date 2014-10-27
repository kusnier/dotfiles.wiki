Install freetds with homebrew: `brew install freedts`

OR Download FreeTDS from http://www.freetds.org

Unzip the file to a directory and from that directory do the following:

    $ ./configure --prefix=/usr/local/freetds
    $ make
    $ sudo make install

(Test the hint under: http://stackoverflow.com/questions/17818688/using-ubuntu-how-do-i-install-dbdsybase-from-cpan )

Download DBD::Sybase
The recommended choice is DBD::Sybase from Michael Peppler.
Despite the name it works for any Sybase or Microsoft SQL Server.
DBD::Sybase uses the ct-lib API and works well

    $ cd DBD-Sybase-0.91
    $ export SYBASE=/usr/local/opt/freetds
    $ perl Makefile.PL
    $ make
    $ sudo make install


## To test:

    #!/usr/local/bin/perl
     
    use DBI;
    
    my $dbh = DBI->connect("dbi:Sybase:server=JDBC", 'guest', 'sybase', {PrintError => 0});
    
    die "Unable for connect to server $DBI::errstr"
        unless $dbh;
    
    my $rc;
    my $sth;
    
    $sth = $dbh->prepare("select \@\@servername");
    if($sth->execute) {
        while(@dat = $sth->fetchrow) {
    		print "@dat\n";
        }
    }
