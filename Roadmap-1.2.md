1. Plack deployment tests and docs

For each of these Plack handlers, we want a documentation that works out of the box. 

    * mod_perl (use lib issues sometimes)
    * FastCGI (looks like the dispatch.fcgi script starts a standalone server)
    * CGI
    * plackup
    * plackup -s Starman

2. use lib issue with scaffolded apps

    * we want the "use lib" thing to be done by Dancer internally. This is almost done in master. But we want to test the new design with old Dancer apps. Basically, we want one Dancer app per Dancer version and run it with the current master version, to make sure we don't break old apps. 
We want to base the detection of the layout on the parentdir and not on the script name.

3. Merge all bugfixes from devel that are not in master