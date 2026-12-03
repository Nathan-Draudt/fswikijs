#pragma section-numbers on
#acl LcnGroup:read,write,delete,revert All:

To create a new snapshot of the Freesurfer tutorial:

 1. login to {{{surfer}}} as username {{{fsurfer}}}
 2. run the script {{{/home/fsurfer/bin/domoindump_fsTutorial.csh}}}
 3. copy the PDF and tar.gz files which are deposited in the {{{/home/fsurfer/moin/final/}}} directory to the {{{/var/ftp/pub/docs}}} directory
 4. delete the old snapshots from the {{{/var/ftp/pub/docs}}} directory
 5. update the [[FsTutorial/SnapShot|SnapShot]] page with the new filenames.

It is well worth having a look at the {{{/home/fsurfer/bin/domoindump_fsTutorial.csh}}} script to see just what a pain in the ass it is to create this snapshot.  The MoinMoin tools are hardly the best around in this regard.

The page numbering process is manual.  First, the Windows utility A-PDF Number, from [[http://www.a-pdf.com/number/index.htm|A-PDF]], is used to stick page numbers at the bottom of the PDF file.  

Once the page numbers are known, then the [[FsTutorial/TOC|tutorial table of contents page]] can be updated with the correct numbers (and the whole process repeated, in order to get this new page into PDF format and re-numbered).  Argh!

And there is the [[FsTutorial/CoverPage|cover page]] as well.
