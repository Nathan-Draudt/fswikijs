#  Mac Setup 

Instructions for setting-up a Mac laptop for use in the Freesurfer course:

 * Install Freesurfer v4.3.0 [[http://surfer.nmr.mgh.harvard.edu/fswiki/Download|from this site]].

If you have an Intel Mac with the Leopard (10.5.6) OS, you will want to install this distribution:

freesurfer-Darwin-leopard-i686-stable-pub-v4.3.0-full.dmg

 * Get a .license file [[https://surfer.nmr.mgh.harvard.edu/registration.html|from this site]].  Copy the .license file (per the instructions on the site) to the /Applications/freesurfer directory.

 * Drag the Terminal app from Applications->Utilities to the bottom of your task bar so that it is always available.

 * Open the Terminal app, and make 'tcsh' your default shell:
{{{
chsh -s /bin/tcsh
}}}
You will be prompted to enter your admin password.  After you do this, then logout and log back in again.  Open the Terminal, and type:
{{{
ps
}}}
you should see:
{{{
  PID TTY           TIME CMD
 9988 ttys024    0:00.13 -tcsh
}}}
where the important item to look for is 'tcsh' displayed as the CMD.

 * Install the tutorial data.  You will need 30GB of free space: 11GB for the compressed download, 18GB after it is uncompressed, at which point the download can be uninstalled.  You can download the tutorial data [[http://magick.mit.edu/buckner_data-tutorial_subjs.tar.gz|from this site]].  Save the file to this location: {{{/Applications/freesurfer/subjects}}}.  After the file has downloaded (it may take an hour), do this:
{{{
cd /Applications/freesurfer/subjects
tar zxvf buckner_data-tutorial_subjs.tar.gz
rm buckner_data-tutorial_subjs.tar.gz
}}}

 * Setup a .cshrc file by opening a Terminal and typing:
{{{
cd ~
pico .cshrc
}}}
and copy this to the file:
{{{
setenv FREESURFER_HOME /Applications/freesurfer
setenv SUBJECTS_DIR $FREESURFER_HOME/subjects/buckner_data/tutorial_subjs
setenv TUTORIAL_DATA $SUBJECTS_DIR
source $FREESURFER_HOME/SetUpFreeSurfer.csh
}}}

 * Now close the Terminal and reopen it.  You should see something like this:
{{{
-------- freesurfer-Darwin-leopard-i686-stable-pub-v4.3.0 --------
Setting up environment for FreeSurfer/FS-FAST (and FSL)
FREESURFER_HOME   /Applications/freesurfer
FSFAST_HOME       /Applications/freesurfer/fsfast
FSF_OUTPUT_FORMAT nii
SUBJECTS_DIR      /Applications/freesurfer/subjects/buckner_data/tutorial_subjs
MNI_DIR           /Applications/freesurfer/mni
}}}

 * To test the install:
{{{
cd $SUBJECTS_DIR
qdec --table qdec/qdec.table.dat
}}}
Goto the Design tab, select 'age', then click 'Analyze', after two minutes a brain should appear in the 'Display' tab.  Click on 'Does the correlation between thickness and age differ from zero?' under the Scalars column, and a pretty picture should appear.
