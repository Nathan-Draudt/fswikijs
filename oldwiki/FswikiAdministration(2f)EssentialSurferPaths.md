#acl AdminGroup:read,write,delete,revert All:

This page lists the important places in surfer.nmr.mgh.harvard.edu which might be of use for administrators to tinker with fswiki. Configure, upgrade and such. 
<<TableOfContents>>
== moin.cgi ==
{{{
/var/www/moin/wikis/fswiki/moin.cgi
}}}

moin.cgi is a python script ( server ) which gets executed every-time someone accesses the wiki. Two essential things are the path of wikiconfig.py which is the wiki configuration file and the !MoinMoin library path. The current configuration has the following options

{{{
# Path of the directory where wikiconfig.py is located.
sys.path.insert(0, '/var/www/moin/wikis/fswiki')

# Path to MoinMoin package, needed if you installed with --prefix=PREFIX
# or if you did not use setup.py.
sys.path.insert(0, '/var/www/moin/wikis/fswiki/lib/python2.3/site-packages')
}}}

== Wiki Configuration ( wikiconfig.py ) ==
{{{
/var/www/moin/wikis/fswiki/wikiconfig.py
}}}
has all the options which enables admins to configure the wiki instance. The file is self-explanatory. See http://moinmo.in/HelpOnConfiguration for a plethora of options.

== Data directory ==
{{{
/var/www/moin/wikis/fswiki/dataw2
}}}

This is where the entire data of the wiki is ( main data, revisions, user details etc.). The migration scripts of the future !MoinMoin versions will need this directory.

=== Installation of a new theme ===
Theme files come with a *.py file and a directory. ( theme.py and theme/ ). The .py file has to be put in 
{{{
/var/www/moin/wikis/fswiki/lib/python2.3/site-packages/MoinMoin/theme
}}}
And my guess is the directory can be put either in 
{{{
/var/www/moin/wikis/fswiki/dataw2/plugin/theme/
}}}
or in the static directory ( see below) to enable them for all the wikis.
{{{
/var/www/moin/share/moin/htdocs/fswiki_htdocs/
}}}

== Python Library Path ==
{{{
/var/www/moin/wikis/fswiki/lib/python2.3/site-packages/
}}}
This is where !MoinMoin library is located. Also my guess is the [[http://xapian.org/download.php|Xapian]] python plugin will have to be installed into this directory.

== Static files ( url_prefix) ==
The static files are located at. These include theme pictures, jpgs, gifs etc.
{{{
/var/www/moin/share/moin/htdocs/fswiki_htdocs/
}}} 
This url_prefix in the wiki is `/wiki` + anything relative to `/var/www/moin/share/moin/htdocs/`. So in our case,
{{{
url_prefix = /wiki/fswiki_htdocs/
}}}
