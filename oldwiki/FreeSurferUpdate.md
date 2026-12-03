== UPDATE file for FreeSurfer snapshot distribution ==
Send questions/comments to analysis-bugs@nmr.mgh.harvard.edu.

FreeSurfer is copyright (c) CorTechs, 1999. All rights reserved.

FreeSurfer is being distributed with executables for
Linux/Intel, Darwin/Mac OS X, and SunOS. This is an alpha release and
has not been extensively tested.  The software is offered "as is"
without any guarantees and should not be used for clinical
applications. See license.freesurfer for additional restrictions. See
docs/license.afni for restrictions on and citations for the use of the
AFNI software package and how to cite it. See docs/license.minc for
restrictions on and citations for the use of the MINC software
package.


Note: These instructions are for updating an existing FreeSurfer
distribution from a snapshot. If you want to install a new FreeSurfer
distribution, you should download the full version from:

http://surfer.nmr.mgh.harvard.edu/download.html

Instructions for intalling a new distribution are at FreeSurferInstallation.


== Unpacking FreeSurfer ==

To unpack the snapshot update, use this command:

$ tar zxvf <the-file-you-downloaded>

This will create a directory called freesurfer-DATE (i.e. freesurfer-030512). In here will be the following files:

  UPDATE                -- this file [[BR]]
  freesurfer.tar.gz     -- FreeSurfer tree

== To update FreeSurfer from the snapshot ==

1. cd to freesurfer-DATE.

2. Enter the command:

     tar xvfz freesurfer.tar.gz

This will create a directory called freesurfer.

3. To update your installation of freesurfer from the one you just downloaded, cd into freesurfer and enter the command:

     ./Update``From``Snapshot.sh <your_freesurfer_directory>

This will compare all the files in freesurfer to all the files in your freesurfer distribution and replace all the files in your freesurfer/ that are different with the ones in freesurfer/ with the ones in freesurfer/. Backups of each file replaced will be made in your freesurfer/ tree.

4. You can now delete the freesurfer-DATE directory, as all new files have been copied to your current installation. You may also delete the file you downloaded.
