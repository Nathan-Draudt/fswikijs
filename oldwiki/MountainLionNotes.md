#acl LcnGroup:read,write,delete,revert All:

= Notes on Mac OS X Mountain Lion Configuration =

== NFS ==

=== mounting pubsw, freesurfer, the repository and network home directories ===
to get the 'usual' /usr/pubsw and /space/freesurfer directories on 'hima', as root:
{{{
cd /etc
mkdir automounts
cd automounts
pico pubsw
}}}
create file pubsw containing this:
{{{
*        -fstype=nfs,rw,bg,hard,intr,tcp gpfsnfs.nmr.mgh.harvard.edu:/gpfs/nsdg01/pubsw
}}}
save file then create file freesurfer containing this:
{{{
*        -fstype=nfs,rw,bg,hard,intr,tcp gpfsnfs.nmr.mgh.harvard.edu:/gpfs/nsdg01/freesurfer
}}}
save file then create file dev containing this:
{{{
*	 -fstype=nfs,rw,bg,hard,intr,tcp amaebi.nmr.mgh.harvard.edu:/local_mount/space/repo/1/dev
}}}
save file then create files homes_001 and homes_011 containing this:
{{{
*        -fstype=nfs,rw,bg,hard,intr,tcp homes.nmr.mgh.harvard.edu:/local_mount/homes/001
}}}
and this:
{{{
*        -fstype=nfs,rw,bg,hard,intr,tcp homes.nmr.mgh.harvard.edu:/local_mount/homes/011
}}}

save file then:
{{{
cd /etc
pico auto_master
}}}
add these lines to the end of the file:
{{{
/nfs/pubsw /etc/automounts/pubsw
/nfs/freesurfer /etc/automounts/freesurfer
/nfs/dev /etc/automounts/dev
/nfs/homes/1 /etc/automounts/homes_001
/nfs/homes/11 /etc/automounts/homes_011
}}}
save file, then link the pubsw used for 64b mac libraries:
{{{
cd /usr
ln -s /nfs/pubsw/1/1/pubsw/MacOS10.6-i686 pubsw
}}}
link the to the build tree:
{{{
cd /
mkdir /space
cd space
ln -s /nfs/freesurfer/1 freesurfer
}}}
link to the repository:
{{{
mkdir /space/repo/
mkdir /space/repo/1/
cd /space/repo/1/
ln -s /nfs/dev/1 dev
}}}
link to the home directories on the network, where <num> is either 1 or 11:
{{{
cd /
mkdir /nfs/homes/<num>
cd /nfs/homes/<num>
ln -s /nfs/homes/<num> 1
}}}
then reboot (or type 'automount -vc'). note that the files on this network drive will have the raw user and group IDs, unless the machine also has network login enabled, or a local account was created with the same user id as used on the network (ie 'nicks' is '6635'), described below.  also note the /1 in the symlinked pathname.  while that directory ('1') doesnt exist, it seems to cause the file system to be recognized (not sure why, but it works).

To get the system to use the network home directory instead of the local home directory (located in /User) open the System Preferences panel, click 'Users and Groups', Control-click the user to get Advanced Options and set the home directory there (e.g. /homes/1/'username'), or an alternative example for login user 'nicks':
{{{
cd /Users
mv nicks nicksold
ln -s /nfs/homes/11/1/nicks
}}}

== Network User and Group IDs ==
At the moment, network login (logging into a machine using NIS (Network Information Services) to retrieve what would otherwise reside in /etc/passwd, /etc/group, and /etc/hosts) doesnt seem to work on Mountain Lion.  So the workaround to allow recognition of some user and group IDs when using a Mountain Lion system is to create an account on the Mountain Lion system using the same username, say, 'nicks' and then when creating the account press Control-click to get Advanced Options and there change the assigned user ID to that used on the network (for instance, 'nicks' is 6635).  Also, groups can be defined and with Advanced Options the group ID can be made the same (eg, 'fsdev' is 160, and 'fsbuild' is 1590).
