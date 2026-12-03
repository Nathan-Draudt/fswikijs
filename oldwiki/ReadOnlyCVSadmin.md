#acl LcnGroup:read,write,delete,revert All:
See [[ReadOnlyCVS]]

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/CVS.aspx
----
<<BR>>
<<BR>>


This section documents how the [[ReadOnlyCVS|read-only CVS server]] was setup.  It is intended for Martinos Center developers. A VM named fsvm was setup on surfer, which implements an instance of Linux Centos to appear on the web as fsvm.nmr.mgh.harvard.edu.  On this virtual machine, in the directory {{{/usr/fscvsroot}}}, there is a copy of the real (read/write) CVSROOT (which is found on the NMR NFS network).  The cvs pserver functionality is used to serve this repository copy.  That was setup by creating a file called {{{cvspserver}}} in the directory {{{/etc/xinetd.d}}}, where the file contains:

{{{
service cvspserver
{
    port = 2401
    socket_type = stream
    protocol = tcp
    wait = no
    user = root
    passenv = PATH
    server = /usr/bin/cvs
    server_args = -f --allow-root=/usr/fscvsroot pserver
}
}}}
If that is ever changed, you will need to type {{{service xinetd reload}}} to restart that service. Now, how does the copy of the real CVS get from its location on the NMR network to fsvm?  That is performed via two cronjobs.  One is run as 'nicks', on the machine 'minerva', which runs the script {{{/space/freesurfer/build/scripts/cp_fscvs}}}, which tars the real CVSROOT, excluding the files we don't want to make public (be sure that {{{/autofs/space/minerva_001/users/nicks/CVSROOT/fscvs_exclude}}} is uptodate via cvs update), and deposits that file in {{{/space/outgoing/fsdev/nicks/tmp}}}.  This is run every night at 2:00AM (and another cronjob at 6:00AM deletes the file).  Then, on fsvm, a 'nicks' cronjob, run at 3:00AM every night, runs the script {{{/usr/fscvsroot/update_fscvs}}}, which wget's the tarball from that publicly accessible temp directory to /usr/fscvsroot and untars it.  Also on fsvm, the files {{{/usr/fscvsroot/CVSROOT/readers and passwd}}} specify the valid usernames.  The {{{update_fscvs}}} script creates these files containing only the username 'anonymous'.  On fsvm, in /usr/fscvsroot, running the script ./cvspasswd.pl, supplying username anonymous, generates a password, which should be copied to the file 'cvspasswdfile', which gets copied to CVSROOT/passwd by the update_fscvs script each night.  That is the password that must be supplied in the instruction in [[ReadOnlyCVS|read-only CVS server]].  That password is found in the script {{{/var/www/cgi-bin/opensource}}} on surfer.  Some other files on surfer relevant to handling [[https://surfer.nmr.mgh.harvard.edu/opensourcereg.html|the opensource registration html page]] include: {{{/var/www/html/opensourcereg.html}}}, and {{{/home/http/FreeSurfer/opensource/*}}}.

Here is the latest (as of 31 March 2011) [[attachment:update_fscvs|update_fscvs script]].
