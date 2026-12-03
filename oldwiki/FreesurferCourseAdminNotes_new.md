## page was renamed from MultiModalCourseAdminNotes
#acl LcnGroup:read,write,delete,revert All:
-----
~+'''Freesurfer Course Admin Notes'''+~

-----
<<TableOfContents>>

=== Setting up a New Laptop ===

==== New Operating System (on Dell Inspiron 17) ====

Install Ubuntu16:
 1. Boot machine and hit the F12 key during boot to get to the BIOS screen.
 1. Select BIOS setup
 1. Go to Secure Boot -> Secure Boot Enable -> Select 'Disabled', then Apply
 1. Go to General -> Advanced Boot Options -> Check 'Enable Legacy Options ROMs', then Apply
 1. Go to General -> Boot Sequence -> Boot List Option -> Legacy, then Apply, then Exit.
 1. Apply changes, which should reboot the computer. Insert the Ubuntu16 external hard drive, and again hit F12 during boot to get to BIOS screen.
 1. You should now see 'Legacy Boot' option. Select USB Storage Device.
 1. Select 'Install Ubuntu'  
 1. Make sure 'Download updates ...' and 'Install third-party software...' are selected (this usually makes wifi setup easier). 'Continue'
 1. Make sure 'Erase disk and install Ubuntu', 'Encrypt the new Ubuntu installation for security' and 'Use LVM with new Ubuntu installation' are selected. 'Install Now' 
 1. Chose a security key: '''brain.map''' Make sure 'Overwrite empty diskspace' is not selected. 'Install Now' 
 1. New York -> English
 1. Computer settings 
  * Your name: computer name (e.g. nmrroot)
  * Your computer's name: also computers name (e.g. nmrclass28)
  * Pick a username: nmrroot
  * Choose a password: Brain.Map
  * deselect 'Log in automatically'
  * select 'Require my password to logn'
  * deselect 'Encrypt my home folder' (because whole drive is already encrypted)
 1. Once installation is complete, remove external drive and reboot.

==== Create nmrclass user ====
 1. Login using the Brain.Map password
 1. Click 'System Settings' -> 'User accounts' 
 1. Click the '+' sign to make a new account:
  * Account Type: Standard
  * Full name: nmrclass
  * Username: nmrclass
 1. Under login Options (on the right) click the 'Password' field and set it to '''brain.map'''

==== Install Packages and Misc Setting ====
 1. Switch to root and install vim and tcsh csh libjpeg62
 {{{$> su nmrroot}}}

 {{{$> sudo apt-get install vim emacs tcsh csh libjpeg62}}}
 1. Adjust some system settings:
  * System Settings -> Power -> Set everything to "Do nothing" or "Dont suspend"
  * System Settings -> Brightnes & Lock -> Turn off screen when inactive for 1 hour 
  * System Settings -> Software & Updates -> Updates (tab) -> Set "Automatically check for updates" to Never 

==== Clean the desktop and set homepage ====
 1. Only have Filebrowser, Firefox, Terminal, System Settings, and Gedit in the side dock. Remove everything else. 
 1. Set firefox settings"
  * Preferences -> General -> Home page -> http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial
  * Preferences -> Search -> Set Google to be default
  * Preferences -> Provacy -> Never Remember history

=== Installing freesurfer and tutorial data ===

==== Install freesurfer ====
Special freesurfer, fsl and matlab packages have been setup so that freesurfer, fsl and matlab can all be installed at the same time:
 1. Download the special freesurfer, matlab, and fsl package from the following location:
 {{{$> wget ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/freesurfer-fsl-matlab-Linux-centos6_x86_64-dev.tar.gz}}}
  * If your on the NMR network, it could be copied from the following directory:
  {{{/cluster/pubftp/dist/freesurfer/tutorial_packages/centos6/freesurfer-fsl-matlab-Linux-centos6_x86_64-dev.tar.gz}}}
 1. Extract it into the home directory of the nmrclass account (as the nmrclass user)
 {{{$> tar -C ~ -xzvf freesurfer-fsl-matlab-Linux-centos6_x86_64-dev.tar.gz}}}

If installing the packages separately then just make sure to set all environment variables correctly:
 1. Download and install !FreeSurfer:
  * [[DownloadAndInstall|FreeSurfer]]
 1. Download and extract matlab runtime:
  * ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/MCRv83.tar.gz
 1. Download and extract fsl:
  * ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/fsl_507.tar.gz
 1. Set all necessary environment variables in the {{{~/.bashrc file}}}:

{{{
## set deflaut location of freesurfer
FSHOME=~/freesurfer

## Set location of tutorial data
export TUTORIAL_DATA=$FSHOME/subjects/tutorial_data

## Set location of FSL (Required for Diffusion and TRACULA tutorials only)
export FSLDIR=$FSHOME/fsl_507

## Set location of Matlab and other Matlab/FSFAST related variables (Required for FSFAST tutorial only)
export FS_MCRROOT=$FSHOM/MCRv83
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH":"$FS_MCRROOT/runtime/glnxa64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH":"$FS_MCRROOT/bin/glnxa64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH":"$FS_MCRROOT/sys/os/glnxa64"
export FS_SPMREG_USE_BIN=1
export FS_MKCON_USE_BIN=1
export FS_SXA3_USE_BIN=1

## Source freesurfer
export FREESURFER_HOME=$FSHOME
source $FREESURFER_HOME/SetUpFreeSurfer.sh
}}}


==== Install the tutorial data ====
 1. Download the tutorial data:
 {{{$> wget ftp://surfer.nmr.mgh.harvard.edu/pub/data/tutorial_data.tar.gz}}}
  * If your on the NMR network, it could be copied from the following directory:
  {{{/cluster/pubftp/data/tutorial_data.tar.gz}}}
 1. Extract it to {{{FREESURFER_HOME/subjects}}} (in this case {{{FREESURFER_HOME}}} is ~/freesurfer):
 
 {{{$> tar -C ~/freesurfer/subjects -xzvf tutorial_data.tar.gz}}}


==== Setup script ====
 1. Add the necessary environment variables to the nmrclass .bashrc file 
 {{{$> cat freesurfer/.bashrc >> ~/.bashrc}}}
 1. Close terminal and open a new one. You should see freesurfer being sourced.
 1. Run the tutorial test script. 
 {{{$> test_tutorial.sh -quick -auto_quit_freeview}}}

 {{{$> test_tutorial.sh --help (for more options)}}}
 1. Run the more complete test:
 {{{test_tutorials.sh -all -auto_quit_freeview -skip_tk_guis -skip_qdec_guis}}}
