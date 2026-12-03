## page was renamed from MultiModalCourseAdminNotes
#acl LcnGroup:read,write,delete,revert All:
-----
~+'''Freesurfer Course Admin Notes'''+~

-----
These notes describe the computer setup, both hardware and software, for use in the Freesurfer course at MGH.  A subset of this setup is also used for R. Savoy's [[http://www.nmr.mgh.harvard.edu/martinos/training/multimodalImaging.php|Multi-Modality Course]], M. Hamalainen's MNE MEG course, and the [[http://www.nmr.mgh.harvard.edu/martinos/training/fMRIVisitFellowProg.php|fMRI training course]]. <<BR>> See also NmrClass notes, and FsTutorial/CourseSetup. <<BR>> <<TableOfContents>>

== User Requirements ==
----
Up to 50 students (or 25 pairs) are taught in the hands-on computer sessions.  The locally supplied laptops each have Freesurfer and tutorial data available via the Mac Mini NFS mount. For the laptops that some users bring to the course to use, it should have Freesurfer and Matlab installed (although optionally these can be supplied by the Mac Mini NFS mount).

The local laptops are mostly Linux (Ubuntu 16) but a few are Macbook Pros, but all are configured with a user account 'nmrclass' (password supplied at the time of the class).

As a side-note, FSL and Matlab are installed on each laptop (in /home/apps).  Freesurfer (w/FS-FAST) is also installed in /home/apps, but is not gauranteed to be the latest version, since currently Freesurfer code is normally served from the Mac Mini.  Each laptop is connected through ethernet to the network, which allows for access to the Matlab license server, and for access to the tutorial webpages. Most laptops have an external 160GB USB drive, which optionally (historically) stores the tutorial data (in /media/disk), however tutorial data is now stored on a pair of Mac Mini servers (gust and haze), accessible via NFS mount (details below).  The external USB disks are no longer used in the Freesurfer course!

Another side note: some of the laptops are also capable of booting Windows Vista, although Windows apps are not used in the course at this time.

The students will be following [[Tutorials|these FreeSurfer and FS-FAST tutorials]].

== Configuration Notes ==
----
The goal of the hardware and software configuration described below is to '''maximize''' laptop performance in terms of application run-speed and graphics performance, and to '''minimize''' the amount of time necessary to setup and tear-down the laptops from course to course.

Maximal performance is achieved by:

 * supplying laptops with a fast CPU and 4GB or more of memory
 * ensuring that the graphics driver is configured to support OpenGL under X-Windows (GLX)
 * having the tutorial data on a solid-state disk on the Mac Mini servers (gust and haze)
 * connecting to these servers through a Gb ethernet switch

A wired connection (ethernet) is used instead of wireless, as prior experience has shown wireless connectivity to be unreliable (eg. worked fine the night before, and failed to work the morning of the course), and for access speed to the tutorial data on the Mac Mini servers.

If you need to setup a Macbook Pro laptop that a user has brought to the course, follow these instructions:

FsTutorial/PersonalLaptopSetup

otherwise, for the laptops owned by mgh, this is how they are setup, which is nearly the same as the FsTutorial/PersonalLaptopSetup, but targeted at the Linux OS and involves creation of an 'nmrclass' account:

=== CentOS and Mac config ===
 * Centos 5 or 6 x86_64 SMP
 * Centos laptops named 'nmrclass<number>', where <number> is 7 - 27
 * user account named 'nmrclass', default shell is bash, with the default password, and user id of 6188 (to match the id for nmrclass assigned for our network by nmr help).

{{{
/usr/sbin/useradd -d /home/nmrclass -s /bin/bash --uid 6188 nmrclass
}}}
 * the 'nmrclass' account .bashrc should contain this:

{{{

export FREESURFER_HOME=/home/nmrclass/freesurfer
export TUTORIAL_DATA=$FREESURFER_HOME/subjects/tutorial_data
export FS_MCRROOT=$FREESURFER_HOME/matlab_8_3
source $FREESURFER_HOME/SetUpFreeSurfer.sh
export FS_MKCON_USE_BIN=1
export FS_SXA3_USE_BIN=1
export FS_SPMREG_USE_BIN=1

export PATH=$FS_MCROOT/bin:$PATH
}}}


{{{
# exit if not an interactive shell
if ($?USER == 0 || $?prompt == 0) exit

alias dir "ls -alF"

xset b off

setenv PATH "/sbin:/usr/sbin:/usr/local/bin":"$PATH"
if ( -e $HOME/bin) then
  setenv PATH "$HOME/bin":"$PATH"
endif

# in case not already mounted, supporting a connected USB HD
mount /media/disk >& /dev/null

# define path to mac mini server NFS mount of apps and data.
# this should be mounted at boot on linux when /etc/rc.local was run
# or created by the Disk Utility on the Mac
set MYOS=(centos6_x86_64)
set NFSAPPS=(/mnt/macmini/apps)
set MYNAME=(`uname -n`)
set NFSDATA=(/mnt/macmini/RW_tutorial_data)

#
# FSL
#
if ( -e $NFSAPPS/$MYOS/fsl) then
  setenv FSLDIR $NFSAPPS/$MYOS/fsl
else
  if ( -e /home/apps/fsl) then
    setenv FSLDIR /home/apps/fsl
  endif
endif

#
# Freesurfer and FS-FAST
#
# data...
if ( -e $NFSDATA/$MYNAME/buckner_data ) then
  setenv TUTORIAL_DATA $NFSDATA/$MYNAME
else
  if ( -e /media/disk/buckner_data/tutorial_subjs ) then
    setenv TUTORIAL_DATA /media/disk/
  endif
endif
if ( $?TUTORIAL_DATA ) then
  setenv SUBJECTS_DIR $TUTORIAL_DATA/buckner_data/tutorial_subjs
  setenv FSFTUTDIR $TUTORIAL_DATA/fsfast-tutorial.subjects
endif
# binaries...
if ( -e $NFSAPPS/$MYOS/freesurfer/SetUpFreeSurfer.csh ) then
  setenv FREESURFER_HOME $NFSAPPS/$MYOS/freesurfer
else
  if ( -e /home/apps/freesurfer/SetUpFreeSurfer.csh ) then
    setenv FREESURFER_HOME /home/apps/freesurfer
  endif
endif
# setup...
if ( $?FREESURFER_HOME ) then
  setenv FSF_OUTPUT_FORMAT nii.gz
  source $FREESURFER_HOME/SetUpFreeSurfer.csh
  echo "FSFTUTDIR         $FSFTUTDIR"
endif

#
# MATLAB
#
if ( -e $NFSAPPS/matlab/bin ) then
  setenv MATLABPATH $NFSAPPS/matlab
else
  if ( -e /home/apps/matlab/bin ) then
    setenv MATLABPATH /home/apps/matlab
  endif
endif
if ( $?MATLABPATH ) then
  setenv PATH "$MATLABPATH/bin":"$PATH"
endif

#
# Diffusion Toolkit and TrackVis
#
if ( -e $NFSAPPS/$MYOS/dtk ) then
  setenv DTK_HOME $NFSAPPS/$MYOS/dtk
else
  if ( -e /home/apps/dtk ) then
    setenv DTK_HOME /home/apps/dtk
  endif
endif
if ( $?DTK_HOME ) then
  setenv PATH "$PATH":"$DTK_HOME"
endif
}}}
 * DHCP is enabled by default (eg. static address is not used)
 * NFS mounting of NMR center drives (/space/freesurfer, etc) is *not* required
 * CentosOS config:
  * /etc/hosts should have the machine name (ie. nmrclass20) in the 127.0.0.1 slot (listed after 'localhost')
  * /etc/rc.local should have the line 'rmmod pcspkr' in it to disable the annoying error beep (note: dont do this on centos 6)
  * /home should be the largest partition (> 10GB), containing /home/nmrclass (and /home/apps/)
  * the empty directory /mnt/macmini should exist (for the mount, shown next)
  * /etc/rc.local has this, to mount the Mac Mini server (gust or haze):

{{{
netstatcode=`netstat -rn | grep 192.168.2.1`
if [ -n "$netstatcode" ] ; then
    mount 192.168.2.1:/Volumes/SSD/Users/Shared /mnt/macmini
    sleep 4
fi
rm -f /home/nmrclass/practice/*
}}}
 * latest ATI or NVidia graphics drivers installed
 * /etc/xorg.conf setup for 1920x1200, can use this one: [[attachment:xorg.conf.ati]], or this one: [[attachment:xorg.conf.nvidia]], which should include these lines at the end:

{{{
Section "Extensions"
    Option "Composite" "Disable"
EndSection
}}}
 * /etc/inittab:  increase default run level to 5, so that it boots to the X login

 * Mac config:
  * open Terminal and: mkdir /mnt/macmini
  * open Disk Utilities (found under Utilities) and create a mount for /mnt/macmini which points to nfs://192.168.2.1
  * when you press Verify it should find and mount the mac mini server (when the laptop is connected to the mini network)
 * nmrclass user account configs include:
  * make Terminal and Firefox icons on the desktop
  * set Firefox homepage to:  https://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials
  * goto that homepage, goto Freesurfer Tutorial page, click on a slide, and set default behavior to open .ppt slide
  * set Preferences to disable system error beep, and to goto terminal window on cursor movement.





=== Laptop Inventory ===

last updated by andrew on Sep 29, 2017

||'''No.''' ||'''Laptop''' ||'''Note''' ||
||0 ||nmrclass8 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass9 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass10 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass11 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass12 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass13 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass14 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass15 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass16 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass17 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass18 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass19 || savoy cabinet (NO LONGER IN USE) ||
||0 ||nmrclass24 || Dell Precision M90 - unknown (Fedora Test Machine) ||
||0 ||lion || Macbook pro - Zeke Not working ||

||1 ||nmrclass20 || Dell Vostro 1720 - closet ||
||2 ||nmrclass21 || Dell Vostro 1720 - closet ||
||3 ||nmrclass22 || Dell Precision M6500 - closet ||
||4 ||nmrclass23 || Dell Precision M6500 - closet ||
||5 ||nmrclass25 || Dell Precision M4600 - closet ||
||6 ||nmrclass26 || Dell Precision M6600 - closet ||
||7 ||nmrclass27 || Dell Precision M6600 - closet ||
||8 ||nmrclass28 || Dell Inspiron 5000 - closet ||
||9 ||nmrclass29 || Dell Inspiron 5000 - closet ||
||10 ||nmrclass30 || Dell Inspiron 5000 - closet ||
||11 ||nmrclass31 || Dell Inspiron 5000 - closet ||
||12 ||nmrclass32 || Dell Inspiron 5000 - closet ||
||13 ||nmrclass33 || Dell Inspiron 5000 - closet ||
||14 ||nmrclass34 || Dell Inspiron 5000 - Zeke desk ||
||15 ||nmrclass35 || Dell Inspiron 5000 - closet ||
||16 ||nmrclass36 || Dell Inspiron 5000 - closet ||
||17 ||nmrclass37 || Dell Inspiron 5000 - closet ||
||18 ||nmrclass38 || Dell Inspiron 5000 - closet ||
||19 ||nmrclass39 || Dell Inspiron 5000 - closet ||
||20 ||nmrclass40 || Dell Inspiron 5000 - closet ||
||21 ||nmrclass41 || Dell Inspiron 5000 - closet ||
||22 ||snow || Macbook pro - Zeke Desk ||
||23 ||zeke || Macbook pro - Zeke Desk ||
||24 ||(no name yet) || 21.5" iMac - Under Zeke desk||
||25 ||(no name yet) || 21.5" iMac - Under Zeke desk||
||26 ||Breck || 21.5" iMac - Under Nick desk||
||27 ||Vail  || 21.5" iMac - Under Nick desk||
||28 ||nmrclass42 || Dell G5 15 - closet ||
||29 ||nmrclass43 || Dell G5 15 - closet ||
||30 ||nmrclass44 || Dell G5 15 - closet ||
||31 ||nmrclass45 || Dell G5 15 - closet ||

Note: nmrclass7 went missing

=== Laptop charger and mouse inventory ===
Last inventory check: Emma on 09/14/2017
 * 25 small black chargers for the newer nmrclass laptops (1 at Zeke's desk, 1 at Emma's desk, 1 with Jean, 22 in the closet)
 * 2 large black chargers for the older nmrclass laptops (closet)
 * 27 mice (1 at Zeke's desk, 1 at Emma's desk, 25 in the closet)
 * 2 mac chargers (1 at Zeke's desk, 1 in the closet)

=== Windows ===
 * keep Windows Vista partition
 * create user 'nmrclass' with the default nmrclass password
 * create Admin account 'NMRadmin' with the password used for Linux root access

== Course Setup and Tear-down ==
=== Notes on room setup and tear-down ===
 * See: FsTutorial/CourseSetup

=== Setting up a New Laptop ===

Installing  Ubuntu16:

 1. Boot machine and hit the F12 key during boot to get to the BIOS screen.
 1. Select BIOS setup
 1. Go to Secure Boot -> Secure Boot Enable -> Select '''Disabled''', then Apply
 1. Go to General -> Advanced Boot Options -> Check '''Enable Legacy Options ROMs''', then Apply
 1. Go to General -> Boot Sequence -> Boot List Option -> Legacy, then Apply, then Exit.
 1. Apply changes, which should reboot the computer. Insert the Ubuntu16 external hard drive, and again hit F12 during boot to get to BIOS screen.
 1. You should now see '''Legacy Boot''' option. Select USB Storage Device.
 1. Select 'Install Ubuntu'  
 1. Make sure '''Download updates ...''' and '''Install third-party software...''' are selected '''Continue'''
 1. Make sure 'Erase disk and install Ubuntu', 'Encrypt the new Ubuntu installation for security' and '''Use LVM with new Ubuntu installation''' are selected.  '''Install Now'''
 1. Chose a security key: '''brain.map'''. Make sure '''Overwrite empty diskspace''' is not selected.  '''Install Now'''
 1. New York -> English
 1. Computer settings:
 1. Your name: computer name (e.g. nmrroot)
  * Your computer's name: also computers name (e.g. nmrclass28)
  * Pick a username: '''nmrroot'''
  * Choose a password: '''Brain.Map'''
  * deselect '''Log in automatically'''
  * select '''Require my password to logn'''
  * deselect 'Encrypt my home folder' (because whole drive is already encrypted)
 1. Once installation is complete, remove external drive and reboot.

Create nmrclass user:
 1. Login to '''nmrroot''' using the '''Brain.Map''' password
 1. Click '''System Settings''' -> '''User accounts'''
 1. Click the '''+''' sign to make a new account:
  * Account Type: '''Standard'''
  * Full name: '''nmrclass'''
  * Username: '''nmrclass'''
 1. Under login Options (on the right) click the '''Password''' field and set it to '''brain.map'''
 1. Logout and log in as '''nmrclass'''

Install packages:
 1. Switch to root and install packages
 {{{ 
su nmrroot
apt-get install vim emacs tcsh csh gnuplot-x11
 }}}
 1. '''System Settings''' -> '''Power''' -> Set everything to '''Do nothing''' or '''Dont suspend'''
 1. '''System Settings''' -> '''Brightnes & Lock''' -> Turn off screen when inactive for '''1 hour'''

Clean the desktop and set homepage:
 1. Only have Filebrowser, Firefox, Terminal, System Settings, and Gedit in the side dock. Remove everything else.
 1. Set firefox preferences:
  * Homepage: http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial
  * Search: google
  * Privacy: never remember history
