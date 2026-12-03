## page was renamed from FreeSurferForMartinosUsers
## page was renamed from FreeSurfer for Martinos Users
= FreeSurfer For Martinos Users =
'''This version of the page is outdated. Please visit [[https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferForMartinosUsers/|the current version of this page]] for the most up-to-date information.'''
=== Multiple FreeSurfer distributions can be accessed from any Linux computer on the Martinos network. This page will show you how to access a FreeSurfer distribution and point you towards some tutorials to help learn how to use it. ===
== Accessing FreeSurfer Distributions ==
'''''Important Note:''' When processing a group of subjects for your study, it is essential to process all your subjects with the same version of !FreeSurfer, on the same OS platform and vendor, and for safety, even the same  version of the OS.  While we continue to work to ensure that results  match across platforms, there are none-the-less system-level libraries  that are OS dependent.  An exception to this rule is that you may view  and edit files across any platform or version, and run some  post-processing tools (outside the recon-all stream) if you check with  us first (for instance you may run the longitudinal processing with  newer versions).''

You may want to consult the freesurfer release notes to read about the changes in the current release(s) before choosing a version of Freesurfer to use [[https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseNotes/|FreeSurfer release notes]].  Should you wish to download and test a version of Freesurfer on your local machine, then please visit the download page [[https://surfer.nmr.mgh.harvard.edu/fswiki/rel7downloads/|FreeSurfer downloads]]

If you are about to process new data with FreeSurfer, then we recommend using the latest release.  As of this writing, the latest Freesurfer release is version 7.4.1 (from June of 2023).  To use the 7.4.1 release as hosted internally on the Martinos Center servers, you would copy and paste this command into your terminal window:

'''Version 7.4.1 release:'''

{{{
source /usr/local/freesurfer/fs-stable741-env-autoselect
}}}
If you are in the process of analyzing data with the previous FreeSurfer version 6 release, then run this command in order to continue to work with version 6:

'''Version 6 release:'''

{{{
source /usr/local/freesurfer/fs-stable6-env-autoselect
}}}
You can also choose the FreeSurfer 7.X.X development stream which is not tested or considered to be as stable as an existing FreeSurfer release. Please note the development stream distribution can change on a daily basis since it accumulates the latest functionality, enhancements and bug fixes (visible from the FreeSurfer git project source control log):

'''Non-release Freesurfer development stream:'''

{{{
source /usr/local/freesurfer/fs-dev-env-autoselect
}}}
To ensure one of the above commands worked, type {{{ freeview }}} into the command prompt, press enter, and see if !FreeView opened. !FreeView is a tool that comes with !FreeSurfer - it lets you look at the data !FreeSurfer creates along with many other files common to MRI research.

== A note on Bash vs TCSH ==
Most of !FreeSurfer is used through typing commands into the terminal. Different labs use different terminal languages - these languages are called shells - some commands you type in to use !FreeSurfer are slightly different depending on which shell your computer uses. Your computer probably uses Bash or TCSH, to figure that out enter the following command into the terminal.

{{{
echo $SHELL
}}}
The output will show a path, the final part of that path will be the name of your shell.

{{attachment:bashshell.png||align="top"}}

If you follow the [[https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/|FreeSurfer Tutorials]] to learn !FreeSurfer, you will be guided through the differences in Bash and TCSH that matter to !FreeSurfer. One example difference is how you would tell !FreeSurfer where to save your processed subject data. Here is how that would look in each shell.

=== Bash ===
{{{
export SUBJECTS_DIR=/some/path_to/your/subjects
}}}
=== TCSH ===
{{{
setenv SUBJECTS_DIR /some/path_to/your/subjects
}}}
If you would like to change shell at any time, type in the name of the shell you would like into the terminal: {{{ bash }}} or {{{ tcsh }}}. Note that new terminal windows will still use your usual default shell.

== Unpacking data from the scanners ==
When you finish scanning, you will "push" your data onto the Martinos DICOM server (bourget). "Unpacking" refers to the process of converting the data into a format that is useful for processing (such as NIFTI or MGZ). First, you have to find your data on the server. To do this, run

{{{
findsession subjectid
}}}
where "subjectid" is the code that you used when you registered the subject on the scanner. You can also use any subset of characters. There are other options that you can find by running findsession with -h. When you run findsession and locate your subject, you will see several fields. Locate the one called "PATH". Eg, it may look something like /cluster/archive/296/siemens/Avanto-25096-20111215-151633-370000. Once you have this, you can run something like

{{{
dcmunpack -src /cluster/archive/296/siemens/Avanto-25096-20111215-151633-370000 -trg /path/to/your/output -auto-runseq mgz -no-exit-on-error
}}}
This will convert all the scans to mgz (ie, FreeSurfer) format and store them in /path/to/your/output. There are other options for dcmunpack which can be found by running it with -help. If you are using FreeSurfer 7.4.X, then dcmunpack will automatically convert DICOMs created on the new (as of 10/23) XA scanners. If you are using 7.3.X, then you will need to add -dcm2niix to the command line. Previous versions of FreeSurfer will not be able to unpack the XA data.

== Learning how to use FreeSurfer ==
Here is a recommended way to get up to speed on using !FreeSurfer:

 1. If you are not familiar with using a Unix terminal, watch this video: https://www.youtube.com/watch?v=6eJMxh7PlOY

 1. Here is a link to online versions of a !FreeSurfer course: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial
  * Each lecture has a corresponding video found here: https://www.youtube.com/channel/UCruQerP8aa-gYttXkAcyveA

  * To get a basic understanding of !FreeSurfer it is recommended to go through all course material up to and including "Quality Checking a Recon". From there you can complete the rest to explore different specific functions of !FreeSurfer, or select tutorials related to the research you plan to do.

== Processing your first subject ==
If you have data you would like to process with !FreeSurfer, you can do so using the command recon-all. An example of how to run this command is below:

 1. First, make sure your computer is set up to run !FreeSurfer. Follow the '''accessing !FreeSurfer''' section above to do so.
 1. Choose a directory where you would like !FreeSurfer to store your processed data. See the '''A note on Bash vs TCSH''' section above to do so.
 1. Navigate to the directory of your DICOM image data with {{{ cd /path/to/data/here }}}, then run the following command:

{{{
recon-all -all -i <one slice in the anatomical dicom series> -s <subject id that you make up>
}}}
Things to note:

 * -all will run all the steps in the !FreeSurfer processing stream. Alternatively, you can run different parts of the stream.
 * -i stands for input. Here, you would specify one dicom file/slice in the MPRAGE scan series you collected ( !FreeSurfer will find the rest of the slices automatically). You could also specify nifti files as input. If you have more than one MPRAGE or input for a given subject, use another -i flag for each one.
 * -s specifies the name of the subject and will create a directory with that name for all the subject's !FreeSurfer output.

The process is complete when the last line printed to the screen (and in the recon-all.log found in the subject's scripts directory) says "recon-all exited without errors". If you run into errors, search the mailing list for help or follow the steps in BugReporting.

== General Linux Help ==
 * Examples of scripts and aliases that can make it easier to source, use, and process with !FreeSurfer can be found [[FsTutorial/Scripts|here]].
 * Some basic information on text editors can be found [[FsTutorial/CreatingTextfiles|here]].

== Need help? ==
 * There is a wealth of knowledge here on the FSWiki. On the top right hand corner is a search bar - be sure to press the '''Text''' option when searching, it offers more results than '''Topic'''.
 * Other resources include an online support archive, see here for more details: https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferSupport

== Other resources ==
You may find these wiki pages helpful as you get started:

 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/UserContributions/FAQ|FAQ]]
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Scripts|Helpful scripts to make working with FreeSurfer easier]]
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials|Complete list of tutorials we offer]]
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/Edits|Complete list of possible edits that can be made to FreeSurfer recons (the structural analysis output)]]
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation|Detailed description of our cortical atlases]]
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/eTIV|Explanation of how total intracranial volume is estimated]]
