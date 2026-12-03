#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Surfer-Maintenance.aspx
----
<<BR>>
<<BR>>
<<BR>>

= Surfer Maintenance =

This page describes various tasks that are performed by Freesurfer developers on 'surfer' (the main freesurfer server).  It requires the login/passwd to surfer.

== Add an article ==
See the [[Zotero]] page for instructions on maintaining our publication database.  PDFs that are not publicly available are stored in /cluster/pubftp/articles, and referenced by the URL item type in a Zotero citation entry.

== Upload new releases ==
As described in the ReleasePlan, the distribution tarballs are uploaded to surfer for public access.  Be sure to check the amount of space on surfer prior to doing so, as surfer disk space is tight.  Typically the existing distributions are deleted (copies kept in {{{/space/freesurfer/build/pub-releases/stable5}}}).

== Hack on MoinMoin ==
The guts of the wiki are found in {{{/var/www/moin/wikis/fswiki}}}.  Styles are found in {{{/var/www/moin/share/moin/htdocs}}}.

== Create a static copy of the tutorial ==
See [[FsTutorial/SnapShot|SnapShot]].
