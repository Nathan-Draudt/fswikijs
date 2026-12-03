#acl LcnGroup:admin,read,write,delete,revert
''This page is readable only by those in the LcnGroup.''

=== For the most up to date information, please see our LCN SharePoint Site ===
[[https://partnershealthcare.sharepoint.com/sites/LCN]]

<<TableOfContents>>

'''PLEASE ADD TO THIS WIKI AS YOU COME ACROSS AREAS THAT NEED IMPROVEMENT'''

= Resources =
== What do I do if I do not know how to do something? ==
 * If you are trying to determine what a specific linux command does, you can type the command followed by --help or you can use the 'man' command to sees the full manual on the command.
 * If you are trying to look up what command does a task, you can use the command 'apropos' to look up common commands who have an action in their documentation.
 * If you want to learn more about a FreeSurfer command, type the command followed by the --help flag to determine what the command does and how to use it. When in doubt about freesurfer, search the freesurfer wiki or mailing archive. You can also email lcn or fsdev to ask if anyone knows a command that does what you'd like to accomplish.

== Where are the most used scripts located? ==
 . /autofs/cluster/exvivo/rock/4/users/hires/scripts

This is a symlink to /vault_006/exvivo/rock/4...

= Grants =
== What are the different grant types? ==
Explained here: https://grants.nih.gov/grants/guide/description.htm

== What's in a grant name? ==
You can tell which institute funds a project from the grant number (the "RR" in one means NCRR, and the "EB" in another means NIBIB).

= Computer Related =
== How do I get a license key for Diffusion Toolkit? ==
 . In order to access Diffusion Toolkit (dtk), you will need a TrackVis license key.  To do this, you can need to sign up for TrackVis here (http://trackvis.org/download/).  You will receive an email with the license key and a link to download the software.  If you already have TrackVis installed, you can use this new license key to access dtk and ignore the download link.  Otherwise, follow the instructions for installing TrackVis.

== How do I find out more information about the machine I am working on? ==
 . To find out how many CPUs you have, do:

{{{
cat /proc/cpuinfo | grep processor | wc -l
}}}
 . For general information about your machine including your processor speed, you can find that in /proc/cpuinfo To find out how much RAM you have (in GB), do:

{{{
free -g
}}}
== If I need to recover a deleted or previous version of a file, do I need to ask Help to retrieve it for me? ==
 . If the file you want to recover is from since the last Sunday at 2:12 a.m., then you can recover the file yourself. ssh to transfer.nmr.mgh.harvard.edu and copy the latest backup of that file from this past Sunday's snaphot. The path to exvivo's weekly snapshot is /autofs/space/vault_006_back/exvivo/exvivo_data_collection. The path to exvivo2 is /gpfs/nsdg06/.snapshots/weekly/exvivo2. If the deleted file is more than a week old, you need to contact Help for the tape backup, but keep in mind migration to tape happens roughly every 45 days so if  you create a file on Wednesday, and accidentally delete it on Friday, then  it's gone forever.

*** ASK HELP FOR NEW EXVIVO2 PATH ***

== How do I change my LibreOffice application settings so files automatically save in a Microsoft Office file format? ==
 . To change your default settings, open the !LibreOffice application you want to change and go to "Tools" > "Options". Then click on the arrow next to "Load/Save". Choose "General". Under the "Default file format" section where it says "Always save as" choose "Microsoft Word 97/2000/XP/2003". (This ensures all Windows users will be able to open your file even if they do not have the latest version of Micrsoft Office.)

== How can I sync my iPhone calendar with Google Calendar? ==
 . If you would like to have all your calendar events in one place, there is a helpful tutorial [[http://www.theverge.com/2012/12/5/3732364/best-way-gmail-google-calendar-iphone-how-to|here]].

== All of my Firefox bookmarks have disappeared! How can I get them back? ==
 . Are you close to going over quota? Check by running "quota" in a terminal window. If the answer is yes, this could cause file corruption of half-writes in firefox. Martinos Help has instructions on how to do a profile wipe'' [[http://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/faq.php#firefoxreset|here]]. ''Make sure if you are following the section on deleting your profile, that you delete the profiles.ini file (if it exists) as well. If you have multiple profiles, you should instead edit profiles.ini to remove the profile you have just deleted.

== Firefox won't save new bookmarks. How can I fix that? ==
 . This could be because the Firefox profile file that is used to created bookmarks (places.sqlite) isn't executable. To find where your Firefox profile is stored, go the Menu > ? (Help button) > Troubleshooting Information and click on "Open Directory" in the Profile Directory row of the Application Basics section. Then go to that directory location in a terminal and run chmod 755 places.sqlite.

== How can I forward a spam email as an attachment to Partners IT? ==
 . ''Thunderbird Instructions: '' Select the SPAM email, under the Message menu, select Forward As, then Attachment. Then send the email to nospam@partners.org ''Outlook Instructions: '' Select the SPAM email, under the Message menu, select Forward Special, then As Attachment. Then send the email to nospam@partners.org ''Apple Mail Instructions: '' Select the SPAM email, under the Message menu, select Forward As Attachment. Then send the email to nospam@partners.org ''Pine Instructions:'' Press H then F to forward as an attachment.

== Linux Related ==
=== How should I transfer large data files from one location to another? ===
 . Instead of using cp or mv to copy large, important data files from one location to another. When you do this, you should use <<BR>>rsync. If the files are really large, you should ssh to transfer (a machine) and then do it so it is faster. Here is the full command:<<BR>><<BR>>rsync -aP /directory/you/are/copying /directory/you/are/copying/it/to/<<BR>><<BR>>This command keeps permissions and partial files. View the help to see <<BR>>everything it does (the -a flag does many things).<<BR>><<BR>>If you want to copy all the files within a directory but not the directory <<BR>>itself, you should do:<<BR>><<BR>>rsync -aP /directory/you/are/copying/from/* /directory/you/are/copying/to/<<BR>><<BR>>If you want to replace a directory (not a file - an entire directory) with <<BR>>a directory that has the same files but is perhaps more updated or has <<BR>>some more files, you must use the previous rsync command and *not* the one <<BR>>before it.<<BR>><<BR>>Please note that any files that exist in /directory/you/are/copying/to <<BR>>that are not in /directory/you/are/copying/from will remain there. They <<BR>>will not be erased when doing the above rsync command. If that's not what <<BR>>you want, you should remove /directory/you/are/copying/to (assuming there <<BR>>is nothing in there that you want to keep) and then do the first rsync <<BR>>command where /directory/you/are/copying/it/to/ is the directory just <<BR>>above where you want your directory to go.

=== How can I give a user permissions to a file/directory that belongs to a group they aren't in? ===
Use the command {{{setfacl}}}.  To recursively add a user to all files and subdirectories inside a directory, run:

{{{
setfacl -R -m u:<user>:rwx <directory>
}}}
To read all changes made to permissions for a directory or file, run:

{{{
getfacl <directory or file>
}}}
To remove a user from this list, you can run

{{{
setfacl [-R] -x u:<user> <directory or file>
}}}
NOTE: You can only change permissions for files which you own.

== How can I crop a bunch of images all at once instead of manually going through each one? ==
 . Caroline uses MATLAB to do this with all of her OCT images. She wrote a script for us that allows you to crop a whole batch of images if the following circumstances are met:
  . -the images are all in one directory
  . -the original images are all the same size
  . -you are cropping all of the images by the same amount
  . It would still be possible if one of these weren't true, but the script would need to be modified and made more complex. The script is located here: /autofs/cluster/exvivo/rock/4/users/hires/scripts/CroppingImages.m

Lilla wrote a couple of scripts to do this. Hers are set up to make a montage of the aseg across subjects.

First, edit and run: 
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/find_common_space_for_all.csh
}}}

then, edit and run:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/align_segs_in_common_space.csh
}}}

then, edit and run:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/view_all_in_common_space.csh
}}}

The view_all script will take a screenshot of each image you specified. Once screenshots are taken, edit and run the following commands:
{{{
#montage pre-processing 
cd /screenshot/dir
foreach f (*png)
  echo FILE $f
  convert $f -shave 100x100 ${f:r}.tmp1.png
  convert ${f:r}.tmp1.png -trim  ${f:r}.cr.png
  rm -f *tmp*png
end
mkdir cropped
mv *cr.png cropped

cd cropped/
set listW = ()
set listH = ()
foreach f (*.cr.png)
  echo FILE $f
  set tmp = `identify $f`
  set dims = `echo $tmp[3] | awk 'BEGIN {FS="x"}{print $1, $2}'`
  set listW = ($listW $dims[1])
  set listH = ($listH $dims[2])
end
set sortedW = `echo $listW | tr " " "\n" | sort -n`
set sortedH = `echo $listH | tr " " "\n" | sort -n`

set maxW = $sortedW[$#sortedW]
set maxH = $sortedH[$#sortedH]

# now resize them all to the same dimensions
foreach f (*.cr.png)
  echo $f
  convert $f -gravity center -background black -extent ${maxW}x${maxH} ${f:r}.RC.png
end

# montage creation

montage -tile 5x4 -mode Concatenate *7.cr.RC.png  montage_segmentations_20.png
montage -tile 5x4 -mode Concatenate *e.cr.RC.png montage_segmentation_outlines_20.png
}}}

== When I try to convert .tiff images to .png, I lose the slice number (run number, etc.) in the renamed .png files. How can I can convert to .png without losing this info in the name? ==
 . Paul wrote a bash script you can run to convert from .tiff to .png that should prevent this from happening. It is located here: /autofs/cluster/exvivo/rock/4/users/hires/scripts/convert_tiff2png.bash


= Scanning =
Information about the scanners at Martinos can be found on the [[https://www.nmr.mgh.harvard.edu/facilities/research-environment|Resources & Research Environment]] page of the Martinos Intranet. (must log-in to access the page)

Helpful website for intro to MRI Physics: https://www.mriquestions.com/index.html

Operation Manual

https://martinos.org/martinos/userInfo/SOP/MR-System-Operation-Safety-Training-150609.pdf

More Operation Rules http://www.nmr.mgh.harvard.edu/martinos/userInfo/safety/MRsuiteRules.php

Schedule Policies http://www.nmr.mgh.harvard.edu/martinos/userInfo/scheduling/schedulingPolicy.php

Some additional details on how to work with the console: http://www.nmr.mgh.harvard.edu/martinos/userInfo/safety/MRscanningTips.php

WIPS: https://martinos.org/intranet/safety/WIP WIPS are non-Siemens sequences that have been added to the scanners.

== Where do we scan? ==
 . We scan in almost all bays at The Martinos Center.  For clarification, when people say the 7T they are referring to the 7 Tesla scanner in Bay 5. When people say the Connectome, they are referring to the 3 Tesla Connectome scanner in Bay 8. The 15 T and 4.7T scanners are small-bore scanners and do not have a bay number. We mostly scan on the human scanners.

== Where are the bays located? ==
 . This map should be helpful in determining where several of the scanners are located:'' ''[[attachment:bldg149-first-floor.png]].   Bay 8 (the Connectome) and the 15T scanners are located in Building 75 (where science and snacks is).  
 ||'''Bay''' ||'''Field Strength''' ||
 ||Bay 1 ||3T ||
 ||Bay 2 ||1.5T ||
 ||Bay 3 ||3T ||
 ||Bay 4 ||3T ||
 ||Bay 5 ||7T ||
 ||Bay 6 ||3T MR/PET ||
 ||Bay 7 ||3T MR/PET ||
 ||Bay 8 ||3T (Connectom) ||



== What is the purpose of each type of scan? ==
 . The lowres scans collected in bay 2 are collected so that we can generate surfaces on the exvivo data that can then be registered to the hires data collected in bay 5. We also scan at 3T primarily for diffusion because it is very hard to do diffusion at 7T. Currently, we use Bay 3.
 . . In bay 5, several different types of scans are collected. These include: solenoid scans, circle coil scans, ec coil scans, and full hemi/brain scans. (We don't really use the circle and ec coils anymore.)<<BR>>
  . --The solenoid scans are scans of specific brain regions that can be fit into a solenoid tube.
  . --The circle coil can be used to scan slabs of tissues - such as the MT area of the brain.
  . --The ec coil can be used to scan a whole hemisphere with specific focus on the ec and mtl region of the hemisphere.
  . --For highres whole hemi or whole brain scans, the exvivo and invivo 32ch coils can be used.

== What is a fieldmap? ==
 * "Field map" could refer to either the main magnetic field (really the deviations from a perfectly uniform 1.5 T or 3 T field), called the B0 field, or the electromagnetic field created by the radio frequency (RF) transmit coil, which can be generated either by the birdcage transmit or body coil in the scanner and is called the B1 field.

 * The "actual flip angle" (AFI) method measures the B1 field.

 * The B0 field map is more commonly measured and so it's often just called the "field map". It's usually measured with a two-TE gradient echo (FLASH) sequence.

 * The B0 field map is used to correct susceptibility/B0 distortions. The B1 field map can be used to correct intensity inhomogeneities.

== What is a parameter map? ==

A parameter map is a synthesized image generated from a set of FLASH images. Each voxel is an estimate of the value of one parameter- for example, a T1 parameter map estimates the T1 value at every voxel. We generate parameter maps using the command [[mri_ms_fitparms]].

== How do I tune a coil? ==
 . Instructions on how to tune a coil can be found here: /autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/scanning_instructions/Bay5_scanning_instructions.doc

== I have a scan by myself, now what? ==
 . Scanning instructions for all types of exvivo scanning can be found here: /autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/scanning_instructions. Advice on troubleshooting scans can be found here: https://freesurfer.net/fswiki/ExvivoScanning

== What do all of these MRI acryonyms mean? What does GE call 'x'? What does Phillips call 'y'? ==

Siemens has a really handy and comprehensive table of MRI acronyms and what each of the MRI vendors calls them (because they all use different acronyms for things).  The table is saved here:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/exvivo_data_collection/scan_misc/mri_acronyms.pdf
}}}

Siemens also has a glossary of MR terms...
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/exvivo_data_collection/scan_misc/Siemens_mr_glossary.pdf
}}}

...a document of artifacts with descriptions:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/exvivo_data_collection/scan_misc/Siemens_magnets_flows_and_artifacts.pdf
}}}

...and a document of intro MR physics resources:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/exvivo_data_collection/scan_misc/Siemens_magnets_spins_and_resonances.pdf
}}}


== I can't log into winscp on the scanner.   What should I do? ==
 . I  am getting the error: "Received too large (1416128883 SFTP packet.  Max supported packet >> size is 1024000 B. The error is typically caused by message printed from startup script >> (like .profile).  The message may start with "This"'. Cannot initialize SFTP protocol. Is the host running a SFTP server?"
 . This happened to Allison Moreau in 2015. The Help Desk (Sam) said to try backing up and resetting your .cshrc file. See http://faq.nmr.mgh.harvard.edu for reset instructions. This worked.
 . Allison eventually determined that sourcing dev in her .cshrc file was causing the problem. It duplicated the output of the "message of the day", which could be seen in a terminal when sshing to door. Winscp was unable to parse this extra text, and hence failed. Help also recommends that you do not source dev in your .cshrc file because if the freesurfer path is ever unavailable or the cluster is ever offline, then your login attempts on any NMR computer will hang.

== How do I cancel a scan slot? ==
See https://surfer.nmr.mgh.harvard.edu/fswiki/LcnAdmin#TimeSlotRules
 ''**from Mary O'Hara's email- 7/14/15 ''

== How do I pay a subject for a scan? ==
 1. Make sure the study protocol used has IRB approval to pay subjects for scans. You can not pay subjects if your IRB does not state that you will. Alternatively, you can not NOT pay subjects, even if they volunteer to do it for free, if your IRB says you will pay subjects. ''(The !FreeSurfer maintanence study pays subjects, SEQ can either pay subject or not, depending what they're doing)''
 1. Before the scan session, the subject is required to fill out paper work for the IRB. One of these forms is the Subject Information Sheet. This form must have the Social Security # field filled out in order to get paid. Unfortunately, if someone does not have a Social Security #, they can not get paid. The Hospital has to keep track of who it gives payments to and report that to the government for tax purposes (after a subject earns so much total $ from participating in research studies, they must pay taxes on that income), which is why it needs the subject's SSN. ''(Some subjects may be understandably hesitant to provide their SSN, since it seems unnecessary. If they still do not want to after you explain the reason why MGH requires it, then they cannot be scanned since we can't scan subjects without paying them if the study protocol says we will pay subjects.) ''Also make sure the subject provided a mailing address where the check can be sent to them.
 1. Make a copy of the Subject Information Sheet and write in the PI and study title. Place it in the "Subject Payment Form" box behind Janice White's desk. Keep the original with the IRB paperwork.
 1. Every 1-2 weeks, Janice goes through all the forms and then gives them to Peter Hickey to review against the fund numbers and budgets. Once Peter has signed off on it, the form is sent to MGH or Partners accounting to be processed.
 1. Subjects should receive their check around 6 weeks after a scan session. This can vary depending on how long it takes for you to drop off the Subject Information Sheet to the box, and how long it is until Janice processes it. Basically, the sooner you get the copy of the form in the "Subject Payment Form" box behind Janice's desk, the better.

== What do I do after our lab is assigned scan sessions? ==
 1. Search for Fischl and Edlow sessions via: https://www.nmr.mgh.harvard.edu/facility/secure/admin/search.html
 We should have slots on bay 5 and bay 3. Some weeks, the start or ending 
 time may vary so pay *extra close* attention to this and don't assume it 
 is the same time/slot every other week.

 1. The "Scan slots" google calendar may already have a recurring event for this. Verify that the dates on the google calendar match what you see in the search above. If an end or start time is unusual, make sure you update the google calendar. The google calendar doesn't list end times unless it is an unusual end time.

 1. To add names, click on the slot, hit the Edit Note button, put all of the research techs' names, save changes. You only need to do this to the first time section in really long slots (i.e. only add technician names for the Friday slot at 2PM when we have reoccurring times slots until Sunday afternoon).

== How do I retrieve Bourget scan data from before January 2015? ==

Paul Raines, 11/30/2017:  Bourget data on volumes prior to 308 (approximately January 2015) is no longer
on network disk.  The data is only on Cloud Bucket backups.  You can retrieve
that data yourself by following these steps:

First, ssh to either transfer or pinto.  Then run {{{ /usr/pubsw/bin/findsession }}} to find the PATH to where the data was (if you don't already know) such as
{{{
/space/archive/227/siemens/Avanto-25096-20090713-111457-265000
}}}
Run
{{{
sudo /usr/etc/fetchsession PATH
}}} where PATH is the PATH from findsession of the data you want to recover.  The recovery may take anywhere from 1-40 minutes depending on how much of the volumes catalog is already cached locally and how big the data is.  At the end of a successful run, the program will output the path to where it put the recovered data which will always be under '''/autofs/space/duplarchive/restore'''.

As we rotate to new volumes every couple of months, the oldest volume will be removed from network disk.  So within a year, 308 will be removed from network disk.  Then 309 and so on.  We aim to keep at least the past two years of data on network disk.

= Recons =
== Bruce (Doug, etc.) are looking at a recon error for me and want me to send them coordinates for the errors. Which numbers in Freeview are the right coordinates? ==
 . If Bruce (or Doug, etc.) ask you to send them coordinates, they are referring to voxel coordinates- the numbers next to the volume name in the dialog boxes at the bottom of Freeview. For example, 163, 108, 137.

== How do I edit a pediatric recon? ==
 . Pediatric recons can require different editing techniques than adult recons. See this wiki for a guide to editing pediatric recons: https://surfer.nmr.mgh.harvard.edu/fswiki/ChildBrainManualEdits

== Exvivo Recons ==
=== Where are the instructions on processing an exvivo recon with FreeSurfer? ===
 . /autofs/cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/INSTRUCTIONS and https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoRecons

=== How can I view a rotated volume in Freeview? ===
 . If you need to rotate a volume, you can use the Transform Volume tool in the Freeview GUI. (Tools -> Transform Volume -> enter degrees to rotate in x, y and z.) Click "Save Volume As". Bruce says we should click the first box on the dialog box that comes up "Do not resample voxel data when saving (only update header)" because rotating the data sacrifices resolution. When you do this, the newly saved rotated volume will not appear rotated if you load it regularly in Freeview. To display the volume rotated, you can either: 1) load it with the original volume (the original volume will serve as a reference to reslice the rotated volume. When you the load the rotated volume alone, it is by default displayed in its native column, row and slice coordinate.) or 2) you can add the "-r" option to your freeview command or check the "resample to standard RAS space" box on the Load Volume GUI dialog box.

= Wet Lab =
== I don't know what to do in the wet lab. Where could I find some guidance? ==
 . Please refer to the[[https://surfer.nmr.mgh.harvard.edu/fswiki/WetLab|WetLab wiki page]]

== How do I pack a brain? ==
 . Watch this [[https://www.youtube.com/watch?v=cCYKXuQ-ggg|video]] to learn how.

== How long can a brain stay in fomblin out of the refrigerator? ==
The rule of thumb is that whenever you can keep it in the fridge, do so. If you're packing and need to keep it out of the fridge, only do so for one-three days. The longest Allison S knows of a brain being packed in fomblin out of the fridge is one week.

= Launchpad =
== What is launchpad? ==
 . Here is documentation on launchpad and how it can be used at the center: http://www.nmr.mgh.harvard.edu/martinos/itgroup/launchpad.html

== Compute clusters and how to use them ==
launchpad and tensor are the cluster of nodes we have here where we can process data. You could process the data on your machine, but that would take longer and slow down your machine. When we send it to the cluster, there are faster processors and much more of them to split up all the jobs we and everyone else in the center is sending to them. Essentially, you have to log in to the cluster, tell it what command (job) you want it to run, and it will find the best node to run that command on.

This is how you would do that:

{{{
ssh launchpad
cd /path/to/data
source /whichever/freesurfer/version/using
setenv SUBJECTS_DIR /path/to/data/if/invivo/data
}}}
**ssh'ing into the cluster is like opening a new terminal window. You have to set all your variables again. If you have aliases that do that, you just need to run those again.

To submit a job:

{{{
pbsubmit -f -m username -c "ENTER COMMAND HERE"
}}}
**"pbusbmit" is the submit command. -f and -m tell it to send an email to the username provided once the job is complete. -c will always proceed the command you want to run enclosed in quotes.

So if I made edits to a subject called mysubject and wanted to rerun it, I would do:

{{{
pbsubmit -f -m astevens -c "recon-all -make all -s my subject"
}}}
It is a good idea to read the documentation Sam sent to you with your account. To sum up the most important parts, do not run anything on the cluster itself i.e. don't run the job without the submit command because that will start the processing on the cluster which is only  supposed to assign jobs to nodes - this will slow it down making everyone mad at you when their jobs aren't getting submitted. Don't try to open freeview or tkmedit in launchpad or tensor. This will slow it down and again people will be mad.

Once a job is submitted you will see something like this on the screen:

{{{
Opening pbsjob_75
qsub -V -S /bin/sh  -m ae -M astevens
/pbs/astevens/pbsjob_75
1034860.launchpad.nmr.mgh.harvard.edu
}}}
**This would mean it is job number 75 I am running.

If you would like to see all the jobs that are running, type:

{{{
qstat
}}}
If you want to see only the jobs you are running, type:

{{{
qstat|grep astevens
}}}
**replacing my username with your username. We are only allowed to run 60  jobs at a time.

If I wanted to delete job 75, I would do:

{{{
del 1034860
}}}
**Note that this is the number that proceeds ".launchpad.nmr.mgh.harvard.edu".

When the job has finished you will get an email that looks like:

{{{
PBS Job Id: 1034860.launchpad.nmr.mgh.harvard.edu
Job Name:   pbsjob_75
Execution terminated
Exit_status=0
resources_used.cput=00:10:58
resources_used.mem=2816332kb
resources_used.vmem=3079348kb
resources_used.walltime=00:28:26
}}}
**As long as it says exit status is 0 that means it finished running the  entire command. If it has a number other than 0, there must have been some error that prevented it from completing the command. It could be 1 or 127, doesn't matter - you'll have to look into the log to see what went wrong.

To do this in launchpad, you would do:

{{{
more /pbs/username/pbsjob_##.e*******
}}}
where ## would be your job number, like 75, and ****** would be that 7 digit number you would use to delete a job. So it would look more like this:

{{{
more /pbs/astevens/pbsjob_75.e1034860
}}}
**usually if you type the job number then .e and hit tab, it will complete the rest for you. This is the error log. If it doesn't show anything helpful or anything at all, try looking at the output log which will show everything that was run and at the bottom the error should be listed:

{{{
more /pbs/astevens/pbsjob_75.o1034860
}}}
To see the command you ran and whether a job is running or completed, you could type:

{{{
more /pbs/astevens/pbsjob_75.status
}}}
If the error is a FreeSurfer processing error (and not just a launchpad or tensor failure), the error can also be found in:

{{{
mysubject/scripts/recon-all.log
}}}
tensor is slower than launchpad (takes twice as long to run a job) but if there are a lot of people running stuff on launchpad, it could pay off to run yours on tensor instead.

== What should I do to check on the status of my job? ==
 . To check on the status of all your running jobs, you can use the following command: qstat/grp $USERNAME

== What should I do to check the output of a running job? ==
 . To check on the output of a running job, run {{{
qpeek -c <job id>
}}}
 . For more output options, run {{{
qpeek --help
}}}

== Who should I contact if I am having a difficulties with launchpad? ==
 . batch-users@nmr.mgh.harvard.edu is the best resource to contact about problems with launchpad - this list serv emails all users of launchpad and the moderators so if others are having similar problems they can also read the solutions.

== What is the deal with running MATLAB on launchpad? ==
 . Every time you run MATLAB on launchpad all the files in ~/matlab get read.  As a result, it is a good idea to move scripts to different directories you load only when you need them for a particular chore.  i.e. store only necessary scripts for the specific chore in your MATLAB directory before sshing to launchpad.

== What are oribi and nike and how do I use them? ==
          These computers are used by LCN only- they are used to process data. You should use them to run jobs quickly, load huge datasets in freeview that use a lot of RAM and run big RAM jobs. Oribi mainly used to process offline recons, which will happen     whenever we collect 200um scans on Bay 5- they are streamed directly to oribi because they take up too much space on the Host computer. You can also use oribi to process jobs instead of launchpad.

To check whether these machines are free, run qstat or top.

To submit to oribi, ssh onto the machine and submit a job like you would on launchpad. There is no need to specify a queue.

Nike, however, schedules to both nike and nicki machines. To submit to the nike queue, run:

pbsubmit -f -m <username> -c "command" -q nike

= FreeSurfer Testing =
 . When asked to process a dataset in dev to see if it fixes something, be sure to freeze that version of dev first and then launch your jobs sourcing that frozen version in order to make sure you are processing all the data with the same build.
 . The build happens nightly (if code is changed. If nothing new is committed, dev won't unneccesarily rebuild that night.)  If someone commits a fix, you won't see the change until the next day unless you ask them to build a fixed version for you on the spot.
 . You can find more explanation about how the builds work on the DevelopersGuide/MartinosCenter.
 . Sometimes builds fail. In order to check on a build, do:

{{{
}}}
If you see stuff scrolling across the terminal window (or the file getting bigger) then the build is currently under way. If you don't see stuff scrolling across the window, or the file doesn't exist, then it is not currently building. You can then look at "build_log-dev-terrier-<date>.txt" to see the last time a build completed.

= Projects =
== What are the ongoing projects in the lab that the research assistants are a part of? ==
 . The Research Assistants are part of several ongoing projects including oct, fhs.... You can learn more by going to the LCN website. Also see ExvivoProjects and the Google Drive RA projects spreadsheet.

== Where can I find information about projects and research materials from previous RAs? ==
Documentation from past RAs regarding projects can be found in the following directory (/autofs/space/andromeda_001/users/lcn/DispensationMaterials). These documents contain information such as data locations, research materials, and information on where they left off on certain projects. 


= Working Remotely =

== Machines with nomachine ==

 * papancha (doug)
 * semmelweis (lilla)
 * druyan (leah)
 * tiamat (matt v.)
 * duiker (andre)
 * oswin (caroline)
 * andromeda (allison)
 * panamint (eugenio)
 * serena (bruce)

== I've downloaded nomachine to my laptop, how do I set it up to work on remotely? ==

Once you've installed nomachine on your laptop you need to configure the settings to be able to connect and work on your desktop remotely. When you're within the partners network, you will see a number of LCN computers that have a nomachine license available for you to connect to and use. Examples of these computers include druyan, oswin, duiker and tiamat (see full list of machines with licenses above). Be sure to check with the current user of that machine whether you can use it to connect through nomachine. You must use use your nmr username and password for connecting (not your partners username).

If you will be connecting and working outside of the partners network, you will need to use the following steps to enable this connection:

1. Open a terminal and type the following line: ssh <nmr_username>@gate.nmr.mgh.harvard.edu -L5940:<name of computer to connect to>:4000 example: ssh <nmr_username>@gate.nmr.mgh.harvard.edu -L5940:druyan:4000
Hit enter and then give your nmr password at the prompt (the same password you would use to unlock your computer at work). All your work in nomachine is supported by this connection from your terminal. If it is interrupted, your nomachine session will stop as well. 

2. Open nomachine, and click on "new" to set up a new connection:

{{attachment:nomachine_1.png||height="500px",width="900px}}

3.Enter the following on each screen, pressing continue between. For localhost, the port number is 5940.

{{attachment:nomachine_2.png||height="500px",width="900px}}
{{attachment:nomachine_4.png||height="500px",width="900px}}
{{attachment:nomachine_5.png||height="500px",width="900px}}
{{attachment:nomachine_6.png||height="500px",width="900px}}
{{attachment:nomachine_7.png||height="500px",width="900px}}

4.After clicking 'Done' on the last screen, you should now see your remote connection available as an icon on your nomachine home screen. Double click on the icon which should bring up a page asking for your username and credentials.

{{attachment:nomachine_8.png||height="500px",width="900px}}
{{attachment:nomachine_9.png||height="500px",width="900px}}

5. Here, you should enter your nmr username and credentials. 

{{attachment:nomachine_11.png||height="500px",width="900px}}

6. Click 'OK' on the following pages and toggle the 'do not ask me again' button to skip these set-up preferences each time you open your remote connection.

{{attachment:nomachine_12.png||height="500px",width="900px}}

7. This should take you to what your work desktop login screen looks like. If the screen is black, click anywhere on the screen to get to this page. Once more, use your nmr username and login to access your desktop.

{{attachment:nomachine_13.png||height="500px",width="900px}}

8. When closing no machine, you have a few options. Clicking the red cross to close the nomachine window on your computer will bring up this box of options:

{{attachment:nomachine_14.png||height="500px",width="900px}}

Use disconnect to close nomachine on your computer but keep any active processes that you may have started on your desktop running. Alternatively, terminate will close no machine as well as any processes that you started during your session.

== Doug's "Improved" Nomachine Instructions ==

I also use the partners VPN -- it makes NoMachine faster than tunneling and also I can mount some of the Martinos filesytem on my windows computer. It's like I'm sitting at my desk.

First, you have to sign up for VPN access through partners.
https://rc.partners.org/kb/article/2894
Indicate that Monica is your manager. She will get an email to approve it.

Then they will send you these instructions for setting up a VPN.
https://www.partners.org/vpn/guides/VPNConnect_Phone-based_PHSMobileWin10.pdf
But it assumes that Cisco Anyconnect is already installed. I had to have an IT agent walk me through the install. Below are the instructions, but I might have missed something here as the IT agent was taking me through it fairly quickly.

For initial set up, right click on Windows Explorer (has to be Explorer for setup) and open as administrator. Go to pvc.portal.org/saml. Install ActiveX, might have to do it manually. Install a 2nd thing at the bottom of the page (?)

Now following https://www.partners.org/vpn/guides/VPNConnect_Phone-based_PHSMobileWin10.pdf Cisco Anyconnect should be in the task menu, move to task bar. Click on it, then enter pvc.partners.org/saml. This will open up a web page (does not have to be Explorer) where enter user name and email; two-factor verify. I can mount some folders as if  were plugged into the Martinos network (but they have to be set up for this)

Incompatiable with tunnel-based NoMachine (can have one or the other). To get around this, create a new NoMachine profile you use when on VPN that goes direct to papancha rather than through the ssh tunnel you make on gate. Follow these instructions https://rc.partners.org/kb/article/2849. But this does require two-factor authentication.

== Using XQuartz ==
*Note, these instructions are for Mac - I'm not sure if it's the same for PC! 

1. Download XQuartz version 2.7.8 (https://www.xquartz.org/releases/index.html), new releases of XQuartz are not compatible with using applications such as Freeview on the machine you will be using remotely.  

2. Once you've downloaded XQuartz, you will need to modify your remote machines' sshd_config file to allow for X11 Forwarding (this will allow for GUI applications to open on your computer just as they would on your linux machine). Go to: 

{{{
cd /etc/ssh
}}}

Edit the sshd_config (you'll need root permission to do this):
{{{
sudo nano sshd_config
}}}

In this file, you'll see two instances of: #X11Forwarding no

Change both of these instances to be: #X11Forwarding yes

and save the file. 


3. Restart your computer

4. Launch XQuartz, and open a terminal and type the following: 
{{{
cd ssh -X <nmr_username>@gate.nmr.mgh.harvard.edu -L5940:druyan:4000
}}}

Once you've logged in, ssh into your machine. For example
{{{
ssh dryuan
}}}

5. Once you ssh into your machine, try launching an application such as Freeview. It may take a second to open, but once it opens you are all set! To use XQuartz in the future, all you will need to do is launch XQuartz at the beginning of your remote session and then ssh using this command: 
{{{
cd ssh -X <nmr_username>@gate.nmr.mgh.harvard.edu -L5940:druyan:4000
}}}


== KSS Website ==
For non-salaried employees, you can clock in remotely using the Kronos website found here:  [[https://kronos.partners.org/wfc/applications/navigator/Navigator.do|Kronos Website]].
Allison must first request that your account be setup on KSS, but once that has been granted, the login information is your Partners username and password.

Once logged in, the homepage should look like this, where you must respond to all of the prompts in order to properly clock in and out, as you would on a Kronos machine at the Martinos Center.

{{attachment:kss_homepage.png||height="500px",width="900px}}

= Miscellaneous =
== I can't think of anything to work on today. What should I work on? ==
If you can't think of anything to work on, you are most likely forgetting something.  But, if you are not:

 * There is always something that needs to be done in the LCN.  The most common things are: Freesurfer help, wiki editing, and processing exvivo recons.  For wiki editing, first look at recent software changes and make sure that they are all properly documented on the wiki.
 * Ask another RA if they need help!
 * Check the FreeSurfer Help mailing list and answer questions.

== Editing Wiki Pages ==
 * If you are just fixing a typo or formatting, click the "trivial change"  box at the top of the edit page so those who are subscribed to learn about  changes don't get additional emails.
 * When you edit the wiki, please add info in the "Comment" field  just below the box where you are making the edits. Here you would want to  briefly describe what you are changing. This helps when we look at the  Info page to see previous versions and are trying to figure out when a  major change happened.
  * You can see this page for examples:  https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoRecons?action=info
 * For more detailed information, see the Evernote note titled "How to Edit the Wiki" under the RA training notebook.

== Harvard ID card for RA's- What should I put down for the faculty sponsor information in section 2 of the application? ==
 * SPONSOR'S NAME: Bruce Fischl
 * AFFILIATION (CIRCLE ONE): HMS
 * HARVARD ID or BML ID NUMBER: 804798400606
 * APPOINTMENT EXPIRATION DATE: 3/9/2017
 * PHONE: 617-726-4897
 * EMAIL:''' fischl@nmr.mgh.harvard.edu '''

 * Application form: https://www.countway.harvard.edu/sites/countway.harvard.edu/files/nodes/53/attachments/20100621_sb_application.pdf
 * Further information: https://www.countway.harvard.edu/about/research-assistants

*NOTE- Research Assitant library cards are only valid for one year and must be renewed each year for $5. To renew your card, fill out the same application, this time checking the "Renewal" box in Section 2, and return it to Countway Library. You can mail the application along with $5 or you can come in person to renew the card. They accept Visa, Mastercard, Cash, and checks. Please make payment out to: Countway Library.

== Where can I find MGH and Harvard logos to put on a poster? ==
A poster template and image files for the MGH and Harvard logos are here:

{{{
/autofs/space/vermis_001/users/lcn/poster_making_template
}}}
