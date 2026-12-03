#acl AdminGroup:read,write,delete,revert All:

MoinMoin 1.6.3 library seems to get messed up time and again.. The problems encountered till now were during Xapian plugin installation and Static tutorial page generation. If the wiki is down ( and Python shows error as opposed to Apache showing error ), keep in mind that there is a backup always at `/var/www/moin/fswiki/lib/python2.3/site-packages/MoinMoin.bak/`

{{{
cd /var/www/moin/fswiki/lib/python2.3/site-packages
}}}

delete the messed up MoinMoin lib ( which is basically the module which runs the wiki )
{{{
rm -rf MoinMoin/
}}}
and copy the backed up lib
{{{
cp -rv MoinMoin.bak/ MoinMoin
}}}
