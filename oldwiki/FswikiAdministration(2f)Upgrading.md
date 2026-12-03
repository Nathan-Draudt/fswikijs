#acl AdminGroup:read,write,delete,revert All:

= Introduction =

This page describes how to upgrade both the MoinMoin wiki engine ( which is the library which runs the wiki ) and the data for the engine. It also describes a few proposals as to how to name different library versions so that 
 * we can revert easily to an earlier version
 * the naming is consistent

Note that throughout this tutorial, the directories which contain the to-be-replaced version will have small xxx's ( like data.xxx ) and the new version directories will have XXX's ( data.XXX). For example, you want to replace 1.8.1 with 1.9.2, the old version is `data.181` and the new one is `data.192`

= Download and Install =

The latest version of MoinMoin should be [[http://moinmo.in/MoinMoinDownload|here]]. One of the first steps after extracting is to read the following 
 * docs/README.migration ( all about migrating the data between versions )
 * docs/INSTALL.html 
 * docs/UPGRADE.html ( or similar )

To install, go to the extracted directory
{{{
python setup.py install --prefix='/home/fsurfer/moin/XXXinstall' --record=install.log
}}} 
The rationale is we install the library in the local fsurfer space and copy the contents to the server as below. Replace the `XXX` with the version number of MoinMoin. For instance, if the latest version is 192, so install it in `192install`

This must have created 3 directories inside `/home/fsurfer/moin/XXXinstall`
{{{
lib/
bin/
share/
}}} 

= Migration of the Data =

One of the bad things about MoinMoin is that the data is not independent of the engine. The wiki-format is enhanced every version ( though it's been saturating ). So along with the engine ( lib/ ) we also need to upgrade the data.

Note that the wiki data in surfer
{{{
/var/www/moin/wiki/fswiki/data.xxx
}}}
is group owned by apache and some of its files can be read only by apache. So, Paul has written a script which creates a backup of the wiki directory at
{{{
/home/fsurfer/moin/copy/
}}} 
So, when migrating, we operate on the data at this directory, copy the data to the wiki directory and ask Paul ( help@nmr ) to set specific permissions on the directory. 

We need to first
{{{
cd /home/fsurfer/moin/copy/fswiki/
vi wikiconfig.py
}}}
and change the `data_dir` to `/home/fsurfer/moin/copy/fswiki/data.xxx`. This is because we will be operating on this directory and the data conversion is in-place so we don't want to disturb the real wiki data directory.

The migration script is found in `/home/fsurfer/moin/XXXinstall/lib/python2.3/site-packages/MoinMoin/script/moin.py`. Go to the directory and do 
{{{
cd /home/fsurfer/moin/XXXinstall/lib/python2.3/site-packages/MoinMoin/script/
./moin.py --config-dir=/home/fsurfer/moin/copy/fswiki --wiki-url=surfer.nmr.mgh.harvard.edu/fswiki/ migration data
}}}
Note that the config directory points to the changed directory containing `wikiconfig.py` above and this file in-turns points to where the data is. This is how the script gets information as to what data to operate on. 
'''''This will take a few minutes'''''

= Copying of relevant files =
== Library ==
{{{
cp -rv /home/fsurfer/moin/XXXinstall/lib/ /var/www/moin/wikis/fswiki/lib.XXX
}}}

== Data ==
{{{
cp -rv /home/fsurfer/moin/copy/fswiki/data.xxx/ /var/www/moin/wikis/fswiki/data.XXX
}}}
Note that xxx is the version which is replaced. XXX is the new version. For example, after the conversion of 1.8.1 to 1.9.2 is over, you would do 
{{{
cp -rv /home/fsurfer/moin/copy/fswiki/data.181/ /var/www/moin/wikis/fswiki/data.192
}}}

== Underlay ==
Underlay contains templates, some wiki engine related files. etc
{{{
cp -rv /home/fsurfer/moin/XXXinstall/share/moin/underlay/ /var/www/moin/wikis/fswiki/underlay.XXX
}}} 

== htdocs ==
htdocs contains some static stuff like favicon, default themes etc.
{{{
cp -rv /home/fsurfer/moin/XXXinstall/share/moin/htdocs/ /var/www/moin/share/moin/htdocs/fswiki_htdocs.XXX
}}}
 * Note that it doesn't go in the default fswiki directory. 
 * Note 2: There are couple of Freesurfer logos in the old `fswiki_htdocs.xxx` directory. You should copy them to the new `fswiki_htdocs.XXX` directory. 
''''' Update: '''''
  - I ''think'' that help@nmr has the htdocs directory set at fswiki_htdocs. The resulting effect is irrespective of what directory you put in wikiconfig.py, it only works if your fswiki htdocs directory is in a directory called `fswiki_htdocs`. I am going to double-check this, but for now, copy all the htdocs/ folder to `/var/www/moin/share/moin/htdocs/fswiki_htdocs` 

== Server and Wiki Config ==
Server configuration file is `moin.cgi`
{{{
cp -v /home/fsurfer/moin/XXXinstall/share/moin/server/moin.cgi /var/www/moin/wikis/fswiki/moin.XXX.cgi
}}}
Wiki Configuration file is `wikiconfig.py`
{{{
cp -v /home/fsurfer/moin/XXXinstall/share/moin/server/wikiconfig.py /var/www/moin/wikis/fswiki/wikiconfig.XXX.py
}}}

= Editing Server and Wiki Config =
In case the new ones are edited, the old ones should be backed up in the same directory. They can be named as `moin.xxx.cgi` and `wikiconfig.xxx.py`.

The directory `/var/www/moin/wikis/fswiki/` already has `moin.cgi` and `wikiconfig.py`. These are the working configurations. The administrator can check these 2 files with the copied `moin.XXX.cgi` and `wikiconfig.XXX.py`. See what's different and ```intelligently merge```. For instance, if the new moin.XXX.cgi is the same ( obviously without the paths the working `moin.cgi` has ) as the working one, the working one shouldn't be disturbed with. 

 * The new `moin.cgi` should be edited such that it points to the `lib.XXX` directory above ( where we copied the library to )
 * The new `wikiconfig.py` should be edited such as it points to the new data and underlay directories ( data.XXX ) and ( underlay.XXX )

This is the part where attention must be devoted to.  

= Permissions =
The new `moin.cgi` should have the same permissions as the old one. 

The new data and underlay directories should have the same permissions as the old ones. Note that during migration, you were operating on the data that is `fsurfer` write-able. But the data which `apache` can operate with is apache group-owned. So email help@nmr to set apache group-owned permissions to 
{{{
data.XXX
underlay.XXX
}}}

Now the wiki should have been updated.
