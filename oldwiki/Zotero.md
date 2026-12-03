#acl LcnGroup:read,write,delete,revert All:

= Zotero - FreeSurfer Citation Management - Local Curator Notes =

== Intro ==

In September 2014, usage of the [[Publications]] wiki page for maintaining a bibliography of FreeSurfer related publications was replaced by the creation of a Zotero Library:

 * [[https://www.zotero.org/freesurfer/items|FreeSurfer Zotero Library]]

Zotero is a freely-available citation manager, with functionality similar to the commercial application !EndNote.  Consult the Help section below for info about Zotero.  The advantages of using Zotero to manage our citations over the wiki page include better search-ability of the study citations, the ability of an end-user to import this citation collection into their own manager (Zotero, !EndNote or !BibTex), and ease of adding new citations.

Zotero has a stand-alone application, and a web-interface (with up-to 300MB of free storage).  A user account named 'freesurfer' was created with the intent of it being used by a designated 'curator' within the Freesurfer group to maintain the collection.

The following are How To instructions for a curator to maintain the collector.  The curator should already be familiar with Zotero from the various help links further below.

== How To ==
=== Become a Curator ===
Anybody in the lab can be a 'curator', and there can be multiple curators.  Specifically, a curator is someone who ties their Zotero installation with the freesurfer Zotero library.  This means if the curator wants to use Zotero to maintain their own citation library independent of the Freesurfer Zotero library, they must take special precautions to avoid overwriting the Freesurfer library.  A 'How To' below discusses how to use your own Zotero library.

These are the people who currently act as curators:

 * Nick Schmansky
 * Lee Tirrell

=== Install ===
At the NMR Center, the stand-alone zotero application is installed on the network (in /usr/pubsw/packages/zotero/current, and a 'zotero' script is in /usr/pubsw/bin).  The same application can be downloaded for each OS type from their website.  In all cases, the first time it is run (type 'zotero' to run within the NMR Center) it will setup itself.  After zotero is finished, do the following :

 * open Preferences and in the General tab, '''de-select''' the 'Automatically tag items with keywords and subject headings' checkbox.  The automatically generated tags are useless.
 * in Preferences, in the Sync tab, '''de-select''' the 'Sync automatically' checkbox.  We want control over when the web-server is updated.
 * in the Sync tab, enter 'freesurfer' for the username, and enter the password (get it from one of the curators).
 * in the Advanced tab, select the Files and Folders tab, and in the Data Directory Location section, under Custom, enter the path {{{/space/freesurfer/zotero}}}.  This is the common storage area for the local copy of the zotero freesurfer library.

In the zotero application, you should now see a library of over 300 citations.   The green arrow in the upper right corner is the 'sync' button, which when pressed, will synchronize local changes with the web server storage (the thing the public sees).  Note that you can choose to reset the local storage by choosing the Reset tab under the Sync tab in Preferences.  Do this with care!

=== Add a citation ===
Let's say you have a link to a publication that uses Freesurfer that you would like to add to the Studies collection.  Do the following:

 * open zotero, and select the Studies collection
 * open Firefox (and its assumed you've installed the Zotero Add-On)
 * using Google Scholar or whatever, find a !PubMed page for that citation
 * a 'Z' or folder link should appear somewhere in the browser.  click it.  a message saying 'Saving to Studies' should appear
 * that's it!  now add a tag

=== Tag a citation ===
The auto-generated tags are useless, so to make searching our collection easier, we've created our own set of tags.  Each starts with 'fs_', such as 'fs_TRACULA'.  To tag a citation, select the citation in zotero (within the Studies collection), then click 'Tags' on the right, then click 'Add' and type in the name of the tag.

=== Create a new tag ===
To make this zotero collection searchable, each citation needs one or more of our own 'fs_' tags.  In the 'Filter Tags' box, type 'fs' to see the existing tags.  To create a new tag, just follow the instructions above for 'Tag a citation' and enter the new name.  Existing names should appear just as soon as you type the letters 'fs'.  To tag a large set of citations with a new tag, you must create the new tag name for a single citation (that is to say, if you were to highlight multiple citations, the 'Tag' tag no longer appears on the right).  Then, to tag a set of highlighted citations once the tag is created, highlight the citation and drag them to the lower left Tag area to the new tag name.

=== Export the library ===
For end-users to import our collection into their !EndNote, Zotero or !BibTex library, the 'Export library' function found in the stand-alone zotero application was used to create those three different export files.  Then they were copied to {{{/cluster/pubftp/dist/freesurfer/zotero}}}.  The curator should periodically create new export files and copy them to that location (using the machine 'transfer').

=== Maintain the 'freesurfer' web account ===
The publicly accessible page homepage, https://www.zotero.org/freesurfer, can be edited by logging-in as 'freesurfer' and then clicking the 'Settings' option in the upper corner.  The text for the homepage can be edited.

=== Maintain your own Zotero library ===
If you want to use Zotero as your own citation manager at your Martinos desk, then you will need to maintain your own copy of the .zotero folder in your home directory.  That is, if you currently are a curator, and already have a .zotero folder created as part of maintaining the freesurfer library, then if you want to use zotero for your own library, you will need to rename the .zotero file, to say, .fs_zotero, and rename it back (after renaming your own .zotero folder) if you want to curate.

== Zotero Help ==
 * [[https://www.zotero.org/support/|Zotero Support Page]]
 * [[http://gradhacker.blogspot.com/2008/03/zotero-review.html|Zotero Review - grad student]]
 * [[http://libguides.mit.edu/zotero|MIT Zotero Help Page]]
 * [[http://ets.tlt.psu.edu/wp-content/uploads/zotero_hot_team.pdf|Penn State Zotero Help Doc]]
 * [[https://library.si.edu/sites/default/files/research/Citation%20Mgmt%20Tools%20Comparison%20Handout.pdf|Comparison of EndNote and Zotero]]
