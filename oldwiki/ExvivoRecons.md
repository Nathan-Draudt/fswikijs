#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information:  https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Exvivo-Recons.aspx
----
<<BR>>
<<BR>>



'''Index''' <<TableOfContents>>

= Project =
The following processing guidelines apply to the majority of ex-vivo data collected for Bruce Fischl. For guidelines on data collection for all these projects, see ExvivoDataCollection. For other information on exvivo projects and data processing see ExvivoProjects.

Please be sure that after you transfer and process data that you change the group permissions so others on the project have access to the data: In addition, make sure to keep notes about which commands you ran so you can retrace your steps if something goes wrong.  This will save you time later!

NOTE: Any scripts which use mri_convert to apply a transform, or use mri_ms_fitparms to create parameter maps use cubic interpolation as of 09/24/2012.

{{{
/usr/pubsw/bin/setgrp -cp <group>  <top most directory where data is located>
}}}
= Processing High Resolution Scan =
Scans are either single echo or multiecho FLASH scans with three or more flip angles (typically FA 10, 20, 45) with a resolution less than 1mm.

== Data Location ==
The main directory is here:

{{{
/cluster/exvivo/rock/4/users/hires
}}}
All data should be symlinked to the main directory.

== 7T Offline Recons ==
For exvivo data that was streamed & not reconstructed on the MR RAID, you will have to do an offline recon. Information on processing offline exvivo data can be found on OfflineReconDylan. Follow the directions on this wiki instead of the directions below. The older method of offline recon processing (using Thomas Witzel's scripts) can be found at OfflineRecon.

==== Problems with the LaCie RAID ====
The !LaCie RAID is registered under Lee's name.  Please contact him if you need the password to view support information on the manufacturer's website, or submit a Support Ticket online.

 . !LaCie Customer login website:
  . https://www.lacie.com/us/mystuff/login.htm
 !LaCie Support phone number:
  . 503-844-4503

As of October 2014, an alarm is set off almost every time this RAID is used.  Please leave a note with either Lee's or your contact information (Lee's email: ltirrell@mgh.harvard.edu ) whenever you leave the RAID on overnight, as the alarm is easy to turn off but extremely annoying!

A guide to how to turn off the alarm is here, so this can be printed and left with the RAID: {{{/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/scanning_instructions/LaCie_RAID_alarm.doc}}}

== Transfer Dicoms from Bourget ==
''(Takes hours sometimes depending on resolution of scan & number of runs)''

Before transferring the dicoms, create a directory for your subject's data in one of the hires partitions that still has space (i.e. /cluster/exvivo):

{{{
mkdir <subjid_hemi_ROI>
}}}
It is important to strictly follow naming conventions. Above, 'hemi' should be substituted with either lh or rh. If a whole brain was scanned, hemi and ROI are not necessary but should be substituted with the bay number and diff if a diffusion scan was done (i.e. C1_bay5 or C1_bay8_diff).

Create a link between the directory you created and the main hires directory:

{{{
cd /cluster/exvivo/rock/4/users/hires/<subjid>
ln -s </location/of/subjid_hemi_ROI> .
}}}
'''Note:''' If this brain has never been scanned before, you will have to first create a parent subject directory for that brain. The name of the directory should just be the subject ID within rock/4/users/hires. For example, /cluster/exvivo/rock/4/users/hires/I34. Within this parent subject directory, directories for each scan session done with this brain are linked.

Use findsession to locate the dicoms on BOURGET and then copy it to the directory you created. ('''do not copy or open files while logged into launchpad'''):

{{{
findsession <name you used to register subject on scanner>
cd /cluster/exvivo/rock/4/users/hires/<subjid>/<subjid_hemi_ROI>
rsync -a <directory given by findsession> .
}}}
Once the data has finished copying, rename the folder created 'dicom'. For example:

{{{
mv TrioTim-18001-20071025-182700-785000 dicom
}}}
== Unpack Dicoms ==
''(Finishes fairly quickly)''

Login to '''tensor''' or '''launchpad''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd  /location/of/subjid_hemi_ROI/dicom
pbsubmit -f -m <your username> -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
Once the dicoms are unpacked, you can go on to the next step.

=== Using Python to Select and Autofill Processing scripts ===
In July 2013, python scripts were written by Maritza Ebling to create most of the scripts needed and put them in the necessary directories. If you use these python scripts, you can skip the details in all the subsequent steps about copying and editing scripts. However, the order of steps as they are laid out on this wiki must still be followed.

There are a couple necessary steps to do before the python scripts can be run.  First you must create some necessary directories.  ('''do not create directories or open files in tensor or launchpad; do this step in a terminal window not logged into either of those'''):

{{{
cd  /location/of/subjid_hemi_ROI  (should be one dir above the dicom dir)
mkdir -p mri/flash
}}}
Next you will need to source scientific python in your terminal:

{{{
source /usr/pubsw/packages/python/2.6/scientificpython/bin/tcsh_activate
}}}
Alternatively, you can have this sourced automatically every time you open a new terminal by setting this up in your .cshrc file.

Then you can set the path to the python scripts:

{{{
setenv PYPATH /autofs/cluster/exvivo/rock/4/users/hires/scripts/maritzas_python_scripts
}}}
This can also be set in your .cshrc file.

After the above has been done, cd to your subject's directory and type:

{{{
python $PYPATH/create_scripts.py --project PROJ
}}}
 * Here PROJ can be one of the following projects: bay5_ec, bay2_lowres, circle_coil, solenoid, or other - the project flag tells script how to parse the scan.log file. See notes about naming conventions below.
 * the --other flag assumes that phase data was collected.  It also assumes that the first non-phase main scan run is an odd scan so to change that you could just add a blank line somewhere in the scan log before the first run
 * plan to add an --other_no_phase option soon
 * you will be prompted to confirm that the directory you are in is your subject's directory

Naming Conventions:  The script expects certain naming conventions for each project so it is a good idea to double check in the scan log your runs and scans are named appropriately.  The script expects the following naming conventions:

 * bay5_ec: flash{fa}_resolution_roi...
 * bay2_lowres: MEFLASH_numechoes_resolution_{fa}deg
 * solenoid: flash{fa}_hires_resolution_TE{te} or flash{fa}_hires_resolution
 * circle_coil: flash{fa}_resolution_...

The scripts parse based on the order in which each parameter appears in the name of the scan.  The names that need to be correct are the flash vs MEFLASH, flip angles {fa}, and ROIs. The other categories arent used so you could have a different name in those areas.

If you do not have these naming conventions you can use find and replace in the scan log to change them to follow the rules.  Alternatively, if your naming convention matches one from another project you could use the project flag for that project and it should parse correctly.

If you want to learn more about the python script, type:

{{{
python $PYPATH/create_scripts.py --h
}}}
Once the python script has been run, there will be scripts in your dicom folder that will convert the dicoms to mgz files and there will be a script in your mri/flash directory that will average your runs and echoes.

== Convert Dicoms to mgz Files ==
''(Finishes fairly quickly)''

After the dicoms are unpacked, we need to convert them to .mgz files. The script used to do this will put the .mgz files in a directory you need to create first (unless you followed the Python script section earlier):

{{{
cd  /location/of/subjid_hemi_ROI  (should be one dir above the dicom dir)
mkdir -p mri/flash
}}}
There are different scripts you could use to convert dicoms to .mgz files.  The simplest of these scripts for single flip angle data is located here:

{{{
/cluster/exvivo/rock/4/users/hires/scripts/convert_dicoms.csh
}}}
This script allows you to just enter the run numbers from the scan.log after the foreach, then all the .mgz files will be named accordingly.   If you have multiple flip angles, just copy  the  command in the script and edit for all other flip angles.  The script looks like this:

{{{
foreach r (3 5 7 9 11)
pbsubmit -f -m <username> -c "mri_convert *-${r}-1.dcm  ../mri/flash/flash20_mtl_120um_run${r}.mgz" ; sleep 40
end
}}}
If instead you would like to rename the .mgz files as run1, run2, etc. rather than the run numbers given in the scan.log, you can copy the following script to your subject's dicom directory:

{{{
cp /autofs/space/rock_004/users/hires/scripts/convert_dicoms_ECscan_multiflip.csh /location/of/subjid_hemi_structure/dicom
}}}
The script will look like this:

{{{
pbsubmit -c "mri_convert *-000019-000001.dcm ../mri/flash/flash20_mtl_120um_run1.mgz"; sleep 20
pbsubmit -c "mri_convert *-000021-000001.dcm ../mri/flash/flash10_mtl_120um_run1.mgz"; sleep 20
pbsubmit -c "mri_convert *-000023-000001.dcm ../mri/flash/flash45_mtl_120um_run1.mgz"; sleep 20
etc.
}}}
You will have to edit each line to apply to this subject. Change the dicom run numbers to correspond to the appropriate .mgz output- see the scan.log in the dicom dir for the run numbers (see note about phase data and every other run below first). Do not use the run numbers for the localizers. Change the flip angle [i.e. the "20" in flash20], the region of interest [i.e. mtl], and the resolution [i.e. 120um] as necessary. Then run the script from your dicom directory in '''seychelles''' or '''launchpad'''.

{{{
./convert_dicoms_ECscan_multiflip.csh
}}}
You will notice that on the list of dicoms in the scan.log, there are double as many runs as you collected. This is because we collect magnitude and phase data. The first run is the magnitude data (which we want to average) and the run following it is the phase data (which we want to convert and keep in a separate directory). The runs alternate in this way with the magnitude data being first and the phase data of the same run following the magnitude data run. For the script above, choose only the magnitude runs (every other run starting with the very first one). For the script below, choose those that were left out (every other run starting with the second run).

Just like for the magnitude data, copy either of the following scripts from the scripts dir in the main directory to this subject's dicom directory.  This script will convert the phase runs and name the .mgz files with the run numbers given in the scan.log:

{{{
/autofs/space/rock_004/users/hires/scripts/convert_phase.csh
}}}
This script will convert the phase runs and name the .mgz files with the run numbers you specify:

{{{
/autofs/space/rock_004/users/hires/scripts/convert_dicoms_ECscan_multiflip_phase.csh
}}}
Make sure to change the names of the .mgz files it creates to be the same as how you named the magnitude data (except with _phase_run* added to it). and run it in '''seychelles or launchpad''':

{{{
./convert_dicoms_ECscan_multiflip_phase.csh
}}}
When the phase data has finished converting, create a phase directory and move all the phase runs into there:

{{{
cd  ../mri/flash
mkdir phase
mv *_phase_run*.mgz phase
}}}
== Converting the dicoms to mgz files ==
Next, you should open up the script in your dicom file by typing (make sure you are still in your subject's directory):

{{{
gedit dicom/convert*
}}}
The file name is slightly different depending on what project you are scanning for.  For instance, for the lowres scans collected in bay 2 the convert file will be named: convert_lowresdicoms.csh

If you also collected phase runs there will be two scripts.  One will have phase in the name and will convert the phase runs to mgz files.  The other one will convert the runs to mgz files. You should confirm that everything is named correctly and that your output file names are what you want them to be.  If you want to change the time between each pbsubmit command change the number after sleep.

Now ssh into launchpad and source dev version of freesurfer.  Cd into your subjects dicom directory and run the appropriate script(s).  If you have collected phase data run both scripts. if you did not collect phase data there will be only one script to run.   For example you could run the script like:

{{{
./convert_dicoms_ECscan_multiflip.csh
}}}
If you collected phase data (i.e. have a script with phase in the name in your dicom dir), once the phase data has finished converting, create a phase directory and move all the phase runs in there:

{{{
cd  ../mri/flash
mkdir phase
mv *_phase_run*.mgz phase
}}}
== Average the Runs ==
''(Takes hours sometimes depending on resolution, number of runs)''

This applies to all project types except for circle_coil scans.  If you are processing a circle_coil scan please proceed to the instructions that can be found here: FindingMT and continue where it walks you through running robust_register scripts

After all dicoms have been converted to .mgz files, we will average all the runs. The runs [i.e. flash20_mtl_120um_run6.mgz] are now located in your flash directory.

{{{
cd  ../mri/flash
}}}
'''''For high resolution data:'''''

The python script should have already created a script called avg*.csh in the flash directory.  Open up the script and verify that everything is named correctly.

{{{
gedit avg*.csh
}}}
For high resolution data collected in bay 5, the script will look something like this:

{{{
pbsubmit -c "mri_motion_correct2 -o flash20_mtl_120um_avg.mgz -wild flash20_mtl_120um_run*.mgz"
}}}
'''Note:''' You can also use the -i flag instead of -wild if you'd like to specify particular runs to average rather than all runs of a certain flip angle.

Then run it from your '''flash''' directory in '''seychelles or launchpad'''''':'''

{{{
./avg_runs.csh
}}}
'''Note'''''':''' mri_motion_correct.fsl is another option to use instead of mri_motion_correct2 but it tends to fail on exvivo data. Martin's robust_register is another option. If there is a lot of motion in between runs, you may want to consider excluding those runs that are hugely different from the others in terms of brain position.

This will create an output file in the flash directory that ends with '_avg.mgz'. This file will be used for orientation. Remove all the log files created to save space:

{{{
flash20_mtl_120um_avg-mc2.xfm
flash20_mtl_120um_avg-mc3.xfm
flash20_mtl_120um_avg-mc4.xfm
flash20_mtl_120um_avg-mc5.xfm
flash20_mtl_120um_avg-mc6.xfm
flash20_mtl_120um_avg.mgz.mri_motion_correct2.log
}}}
== Make Parameter Map for Averaged Volumes ==
Make  parameter maps for the averaged volumes (uses averages to create T1 and  PD maps and aligns images) in the subjects' mri/flash dir in '''seychelles or launchpad''':

{{{
cd <subjid_hemi_recon>/mri
mkdir parameter_maps
cd flash
pbsubmit -c "mri_ms_fitparms -cubic flash*avg.mgz ../parameter_maps"
}}}
'''Note:''' If fitparms fails to complete, it may have been terminated by launchpad because it needed more than 7GB of virtual memory.  If that's the case rerun your pbsubmit command with "-n 2" or "-n 3" included before the "-c" flag.  ex: pbsubmit -n 2 -c "mri_ms_fitparms...".  This will increase the amount of memory and the number of CPUs allotted to your launchpad job.  Click [[http://www.nmr.mgh.harvard.edu/martinos/itgroup/launchpad.html|here]] for details.

For EC scans with flip angles of 10, 20, and 45, this will create the following volumes in the parameter_maps directory:

{{{
flash10.lta  flash20.lta  flash45.lta  PD.mgz   T1.mgz
flash10.mgz  flash20.mgz  flash45.mgz  sse.mgz
}}}
'''Note:''' Alternatively, you can ssh into '''icepuff1''' to make parameter maps.

'''Note:''' Be sure you are submitting averages of the same number of runs (ie. you  cannot submit both a 3 run average and 6 run average at the same time).  For example, if you have a 6  run average for FA 20 and 3 run averages for the other FAs, you will have to create two 3 run averages for FA 20, then submit only the 3 run averages (there will be four) to mri_ms_fitparms.

== Orient the Volume ==
Change the group permissions so others on the project have access to the data:

{{{
cd /autofs/space/rock_004/users/hires/
/usr/pubsw/bin/setgrp  -c  <group>  <subjid_hemi_structure>
}}}
Since the brain is not put in the scanner in the expected direction (i.e. head first supine), it must be oriented to the correct radiological orientation.

Open the average volume with orient_mri or freeview to rotate it. Freeview is prefered if you perform any rotations that are less than 90 degrees since it saves a registration matrix.  If you use Freeview, when you save the rotated volume, although it appears to be cut off, it will not be cut off when you save it. Updating it on the fly within Freeview is costly, so it was designed this way to keep it fast.

{{{
cd  /location/of/subjid_hemi_structure/mri/flash
orient_mri --volume flash_MT_150um_avg.mgz
}}}
See the [[orient_mri|orient_mri wiki page]] for directions on its use. Save the oriented volume with _ras added to the end (i.e. flash_MT_150um_avg_ras.mgz) within the flash directory.

'''Note:''' orient_mri in freesurfer dev seems to have problems, so use freesurfer stable orient_mri instead.

== Add Information to Case Status ==
 * The first time a sample is scanned under the pmb irb, please log the date of the scan in '''case_status''' under the '''"scanned under pmb irb?"''' column. Then add a note to the cell that includes the findsession name
  * If the sample was scanned as a hemi first but then blocked into smaller pieces, take the date of the whole hemi scan and put it in the '''"scanned under pmb irb?" '''column for all the small samples. In the note that has the findsession name, also add in "date of whole hemi scan"  so that people know this was the date the hemi was scanned
 * In the '''"counted in CR?"''' column, please put an "N" to indicate that this sample was not counted yet in our annual total for the irb.

== Optional Project-dependent Steps ==
=== Making Labels ===
If you need to make a label of ec, pc, v1 or any other ROI, follow these directions. Make a directory to save the labels (it should be outside of the mri dir):

{{{
cd  /location/of/subjid_hemi_structure
mkdir label
cd mri/flash
}}}
Open the volume in freeview:

{{{
freeview -v flash_MT_150um_avg.mgz
}}}
Have Jean look at the ROI and advise on how far anterior it starts and how far posterior it ends. Create a new volume in freeview and change it to heatscale so you can see the anatomy underneath. You want to use a fairly large brush to cover most of EC although it isn't necessary to cover all of it. Do not go into the white matter. If it's ec, save the label as {{{?h.highres_area28.mgz}}}. If it is pc, save the label as {{{?h.highres_area35.mgz}}}.

See InferringArchitectonics wiki page to map the label from the highres volume to the lowres volume

=== Register High Res Volume to Low Res Volume ===
This step and those immediately following cannot be done until the low res scan has been processed.

'''''Using Register:'''''

Before registering the volumes, they need to be converted to mnc files and the hires.mnc needs to be moved to the hemi's recon directory:

{{{
mri_convert flash_MT_150um_avg.mgz rh.highres_area28.mnc
mv rh.highres_area28.mnc <subjid_hemi_recon>/mri/transforms/rh.highres_area28.mnc
cd <subjid_hemi_recon>/mri
mri_convert orig.mgz orig.mnc
mv orig.mnc transforms/orig.mnc
cd transforms
}}}
Make sure you have enough space before attempting to register or else you will lose all your work:

{{{
register -rgb orig.mnc rh.highres_area28.mnc
}}}
Register will open. You can change the colors of the images. The image on the left is the low res and you can choose the Gray button underneath it to change the color to gray. The image in the middle column is the high res volume. Choose the Hot button to make it orange. Use the slider above the color buttons to adjust the contrast. You can zoom in on each image by hitting Shift and scrolling with the middle button. You can move the image by hitting Shift and clicking the left mouse button.

Note: If you don't see the volumes in register when you try to open them but blank space instead, try converting the volumes using {{{mri_convert -odt uchar volume.mgz}}}.

Before placing tags, choose the button on the left menu that says Transform Type and choose the option that says Full Affine 12 Parameter and hit close. Do this any time you open register.

You want to scroll through the slices (use middle button to scroll) and find your region of interest. You want to place about 6 tags around the ROI in all different directions (anterior, posterior, inferior, superior, medial, lateral). Each tag should be placed in the same location in the low res as the high res. After all tags are placed, the 2 volumes should be transformed and registered to each other so that the label drawn on the high res volume will fit in the right place on the low res volume.

To place tags you left click on a location in the low res volume and then left click on the same location on the high res volume (the 2 volumes are likely to be oriented a different way so will have to find the matching orientation and figure out how it compares to the other). Then right click over the place you put the last tag to register the two. To delete a tag, look on the bottom left of the screen and click on the last Dst: box (which will be the last tag you made) and click on Delete Tag on the left menu.  **Note: Oliver says that the volumes should be 'synced' when placing tags.

The right column will show you the 2 volumes on top of each other and you can check if your ROI is lining up. Use the slider underneath this column to switch between the 2 volumes to see how well they line up.

When placing tags, try to find an area with good contrast. Check all 3 orientations of a volume to the 3 orientations of the other volume to make sure at least 2 are looking the same. Since the brain is scanned on different occasions, they may not line up exactly the same and you can't just trust one orientation when placing tags.  Keep in mind that the accuracy of your tags is much more important than the number of tags you place.

When done, in the box in the left menu above Save Tags, click on it and start typing the name you want to save the tags under: ?h.lowres_area??.tags Then hit Enter and then click the button that says Save Tags. Do the same for the Transform calling it ?h.highres_area??.xfm.  Use area28 for entorhinal cortex and area35 for perirhinal cortex.

If opening volumes in register at a later time and need to load tags, do the same as you would if saving the tags but hit load tags instead.

'''''Using Bbregister:'''''

Make sure that both your low res volume and high res volume have correct radiological orientation.  Initialize using tkregister2:

{{{
tkregister2 --mov /path/to/hires --reg ?h.highres.area??.dat --regheader --s <subjid_hemi_recon> --?h-only --surf
}}}
Once tkregister2 opens, use the rotate brain, translate brain, and scale brain sliders to move the hires volume into approximate correspondence with the lowres volume.  Try to line up the two volumes in the coronal, sagittal, and horizontal views.  Go back and forth between Target and Moveable to check your registration.  When you are satisfied that it's close, hit SAVE REG, which will save a .dat transform with whatever name you gave it above.  The registration doesn't have to be perfect, but it should be pretty close.

Use the .dat transform that you created with tkregister2 as the initialization step in the bbregister command:

{{{
bbregister --mov /path/to/hires --init-reg ?h.highres.area??.dat --?h-only --reg ?h.highres.area??.bbr.dat --t2
}}}
Check the registration using tkregister2 again:

{{{
tkregister2 --mov /path/to/hires --reg ?h.highres.area??.bbr.dat --surf --?h-only
}}}
=== Intensity Normalize a High Res Volume ===
In some cases, you may need to add control points to the white matter in order to make the wm intensity values more uniform depending on what project the case will be used for. Follow the directions below if this is needed.

Open the volume in scuba or freeview:

{{{
freeview -v flash_MT_150um_avg.mgz
}}}
In Freeview, go to File > New Point Set and choose control points. Left click to add control points well into the white matter on every other slice. Be careful not to put any on subcortical structures. Save control points as control.dat in flash dir. (For scuba, choose Markers from the Tool Panel and set the limit to 1,000. Middle click to place control points.) Then run:

{{{
mri_normalize -sigma 30 -noconform -fonly control.dat -n 1 -no1d flash20_MT_100um_avg_ras.mgz flash20_MT_100um_avg_ras_norm.mgz
}}}
= Processing Surface Reconstruction =
Collect '''multi echo''' (8 echoes) FLASH 1mm isotropic data for flip angles of 30, 25, 20, 15, 10 and 5 degrees.'''***'''

== Data Location ==
The recon directory is here:

{{{
/cluster/exvivo/rock/4/users/hires/recons
}}}
All recons should be symlinked to this recon directory '''and''' the case's main directory in rock/4/hires. See ExvivoDataCollection for information on directory organizing & naming conventions.

== General Guidelines ==
 * Keep track of the command lines that were run in a NOTES file so that if need be, these steps can be replicated to diagnose a problem or rerun the data with a newer version of !FreeSurfer.
 * Copy scripts from the main scripts directory (/cluster/exvivo/rock/4/users/hires/scripts) to your subject's scripts directory & edit/run them from there. Do not edit the scripts in the main scripts directory!
 * Before using any script, open it, read the comments, change the username to yours if one is included, and make sure nothing else needs to be edited before running it.
 * If your scan was done in fomblin, use the modified version of the scripts here:

{{{
/cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts_fomblin_version***
}}}
*This version removes the use of the fluid label and its associated components since fluid is not distinguishable from air in fomblin scans.

 * The following directory structure is assumed:
  * the orig.mgz is in the mri dir <<BR>>
  * label dir: contains gm, air, fluid, wm labels & any ROI labels<<BR>>
  * mri/parameter_maps -> results from running mri_fitparms<<BR>>
  * mri/flash/opt_files -> contains all the files created by the opt scripts<<BR>>
  * mri/reg_runs -> contains registered runs from robust_register script<<BR>>
  * mri/reg_echoes -> contains registered echoes from robust_register script

== Transfer Dicoms from Bourget ==
Before transferring the dicoms, create a directory for your subject's data in one of the partitions on the network that still has space:

{{{
mksubjdirs  <subjid_hemi_recon> (this command makes all the relevant freesurfer directories i.e. mri, surf, etc.)
cd <subjid_hemi_recon>
mkdir -p mri/flash
}}}
Locate dicoms on BOURGET and copy them to the directory you created, <subjid_hemi_recon>.

{{{
findsession <name you used to register subject on scanner>
cd /cluster/exvivo/rock/4/users/hires/recons/<subjid_hemi_recon>
rsync -a <directory given by findsession> .
}}}
Important: Change the group permissions for the dicoms (not just the  dicom folder) to the group 'recon'.

Rename the transferred dicom directory to 'dicom', for example:

{{{
mv TrioTim-18001-20071025-182700-785000  dicom
}}}
As mentioned previously, now is the time to create the necessary symbolic links if you have not done so already. Create a link between the directory you just created for this scan and the recon directory. Also create a link between the directory you created and the case's main directory located in rock/4/users/hires.

{{{
cd /autofs/cluster/exvivo/rock/4/users/hires/recons
ln -s /location/of/<subjid_hemi_recon> .
cd /autofs/cluster/exvivo/rock/4/users/hires/<subjid_hemi>
ln -s /location/of/<subjid_hemi_recon> .
}}}
 . '''Note:''' If this case has never been scanned before, you will first need to create the case's main subject directory in rock/4/users/hires. The name should only include the subject ID number and hemisphere (<subjid_hemi>). See ExvivoDataCollection for more information on naming conventions. Within the case's main directory, you'll find links to the various scan sessions done on the case.

== Unpack Dicoms ==
Login to '''launchpad''' or '''tensor''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd /location/of/<subjid_hemi_lowres>/mri/dicom
pbsubmit -f -m <your username> -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
 . Your own machine can handle unpacking data just fine but will likely take much longer.

== Convert Dicoms to mgz Files ==
After the dicoms are unpacked, we need to convert them to .mgz files.

Copy the convert_dicoms script from the scripts dir in the main directory to this subject's dicom directory:

 . '''Note:''' Do not open or copy files in a terminal connected to launchpad!

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/convert_lowresdicoms.csh  /location/of/<subjid_hemi_recon>/dicom
}}}
The script will look like this:

{{{
foreach e (0 1 2 3 4 5 6 7)
  pbsubmit -c "mri_convert -nth ${e} *-000002-000001.dcm  ../mri/flash/mef30_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000003-000001.dcm  ../mri/flash/mef25_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000004-000001.dcm  ../mri/flash/mef20_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000005-000001.dcm  ../mri/flash/mef15_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000006-000001.dcm  ../mri/flash/mef10_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000007-000001.dcm  ../mri/flash/mef5_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000008-000001.dcm  ../mri/flash/mef30_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000009-000001.dcm  ../mri/flash/mef25_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000010-000001.dcm  ../mri/flash/mef20_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000011-000001.dcm  ../mri/flash/mef15_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000012-000001.dcm  ../mri/flash/mef10_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -c "mri_convert -nth ${e} *-000013-000001.dcm  ../mri/flash/mef5_run2_echo${e}.mgz" ; sleep 40
end
}}}
Edit the script as necessary to apply to your case's scan session. Specify the dicom name that corresponds with the correct flip angle after referring to the scan.log in the dicom dir. Add/delete a set of runs [run1, run2, etc.] for the amount of runs acquired. Then run the script from your dicom directory on '''launchpad'''.

{{{
./convert_lowresdicoms.csh
}}}
This will take awhile to submit the jobs.

== Average the Echoes for each Flip Angle ==
After all dicoms have been converted to .mgz files, we will average together all the echoes for each flip angle.

 . '''Checking your data:''' Ideally, you'll want to quickly look at each .mgz file created in the above step to look for artifacts, motion, or other problems. If pressed for time, it is usually sufficient to compare the same echo across runs & flip angles before proceeding to this step. However, be sure to check the averages created in this step thoroughly. If you notice anything strange, you'll want to go back and inspect the individual runs and echoes & consider excluding problematic ones.
 . '''Purpose:''' The averages created in this step may be used to segment the wm and gm later on. Historically, they were used to run mris_exvivo_surfaces which we no longer do. We are investigating whether this average step is still necessary.(???)

The echoes [i.e. mef5_run2_echo6.mgz] can be found in the flash directory. Typically, there will be 8 echoes per flip angle (and 6 flip angles).

{{{
cd  ../mri/flash
ls
}}}
You should see something like this for each flip angle (below is an example for flip angle 10):

{{{
mef10_run1_echo1.mgz     mef10_run2_echo1.mgz
mef10_run1_echo2.mgz     mef10_run2_echo2.mgz
mef10_run1_echo3.mgz     mef10_run2_echo3.mgz
mef10_run1_echo4.mgz     mef10_run2_echo4.mgz
mef10_run1_echo5.mgz     mef10_run2_echo5.mgz
mef10_run1_echo6.mgz     mef10_run2_echo6.mgz
mef10_run1_echo7.mgz     mef10_run2_echo7.mgz
}}}
 . '''Tip:''' If the flip angle is not included in the scan name, run mri_info on each scan to find out the flip angle.

 . '''Note:''' If you only have one run, this step can be skipped. You may need to make copies of the single runs to files named '_avg' for other scripts to work (???).

For multiple flip angles at low resolution, you will want to copy the following script to your flash directory:

{{{
cp  /cluster/exvivo/rock/4/users/hires/scripts/avg_runs_perFA.csh  /location/of/<subjid_hemi_lowres>/mri/flash
}}}
The script looks like this:

{{{
foreach fa (5 10 15 20 25 30)
pbsubmit  -c "mri_average -noconform mef${fa}_run*_echo*.mgz  mef${fa}_avg.mgz"; sleep 100
end
}}}
 . '''Tip:''' If asked to compute the root mean square (rms) of the echoes rather than the average, add the flag -sqr.

Run the script from your flash directory on '''launchpad'''.

{{{
./avg_runs_perFA.csh
}}}
This script will create output files in the flash directory that end with '_avg.mgz' for each flip angle (i.e. mef30_avg.mgz).

 . We may average across the echoes within a run and we may average across the runs for each flip angle (ranging from 5 to 30).  We do not average across flip angles. When we change the orientation later, we are orienting only the average of each flip angle.(???)

Once the averages have been made, you want to load each average in freeview to check for any problems (artifacts, bad contrast, phase runs that shouldn't have been included). Any flip angle that has a problem could be excluded. Flip angles with good contrast between wm and gm with no artifacts may be used as the orig volume.

{{{
freeview -v mef30_avg.mgz mef25_avg.mgz mef20_avg.mgz mef15_avg.mgz mef10_avg.mgz mef5_avg.mgz
}}}
Copy the mef${fa}_avg.mgz files from the flash dir to the mri dir so they can be used for making surfaces (we make copies because they will be reoriented and conformed later on). This step might not be necessary anymore (???):

{{{
cd <subjid_hemi_recon>/mri/flash
cp  mef??_avg.mgz ../   {*Note: ?? is for 2 digits [30] and ? is for 5}
cp mef?_avg.mgz ../
}}}
== Make Parameter Map for Averaged Volumes ==
Make parameter maps using '''launchpad''' or one of the icepuffs if the data is large. Parameter maps are different contrasts (PD, T2, T2*, etc.) and flip angles synthesized by fitting the data collected to a model.

 . In order to generate a T2* volume, multiecho data is needed & each echo must be individually specified when submitting them to mri_ms_fitparms.

Copy the robust_register_lowres.csh script to the flash dir then edit it if necessary:

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/robust_register_lowres.csh  /location/of/<subjid_hemi_lowres>/mri/flash
}}}
 . This script assumes 2 runs of each flip angle were collected and need to be registered to each other. It averages across the echoes and flip angles and uses those averages to register the runs. If only one run of each flip angle was collected, this script is not necessary (instead you can call each echo individually). However, if there is motion between the flip angles, you should use robust_register to register them. For low res, it may be overkill to use robust_register and create all these averages. We are investigating whether this step can be skipped (???).
 '''Tip:''' To run mri_ms_fitparms without the motion correct use -n 0 in your command which you should do if you used robust_register on the individual echoes for motion correction.

This will ultimately create a parameter_maps directory in the mri dir and the parameter maps will be saved there. The results will look like this:

{{{
flash10.lta  flash15.mgz  flash25.lta  flash30.mgz  PD.mgz   T2*.mgz
flash10.mgz  flash20.lta  flash25.mgz  flash5.lta   sse.mgz
flash15.lta  flash20.mgz  flash30.lta  flash5.mgz   T1.mgz
}}}
 . '''Tip:''' It's a good idea to take a look at the sse.mgz and compare it to past scans. It is a measure of the error in the fitting of the parameter maps and you shouldn't be able to see much anatomical structure in it.

Check and change the group permissions if necessary so others on the project have access to the data:

{{{
cd /autofs/space/rock_004/users/hires/recon
/usr/pubsw/bin/setgrp -c <group> <subjid_hemi_lowres>
}}}
== Version 6: Bruce's method for data collected 2017 - ?? ==
See previous methods/versions here: HistoricalExvivoLowresRecon.

== Create the Opt Volume ==
The series of scripts described next create a volume optimized for wm and gm contrast (and thus called the "opt volume"). The opt volume allows for an improved wm segmentation as well as an improved reconstruction of the pial surface compared to our previous methods.

All the opt-related scripts can be found here:

{{{
/cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts'''***'''
}}}
=== Average the Runs for Each Echo ===
Copy the avg.csh script from the main scripts directory to your flash dir:'''***'''

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/avg.csh /<subjid_hemi_lowres>/mri/flash
}}}
Create mef*_echo*_avg.mgz files by running avg.csh in the flash dir. These averages will be used by the compute_optimal_combo.m script later. If you have only one run of each flip angle, you will need to add 'avg' to their file names so this script will find them or amend the script. (???)

 . '''Tip:''' This step can be done at the same time as you make parameter maps in the previous step.

=== Create Class Labels ===
Create air, gm, wm, and fluid labels on one of the parameter map volumes or any other volume that allows you to easily see those 4 distinctions. Save labels in the subjid_hemi_lowres/label dir (as gm.label, wm.label, fluid.label, air.label). If the scan was done in fomblin, the fluid label is not needed (however, you have to use different scripts ???).

 . '''Tip:''' The air and fluid labels can easily be done on any one of the single echoes or averages (???).

It is important to draw the labels on a volume that has ''not'' been rotated or conformed.

To do this in freeview, select "new ROI". Draw labels throughout the brain on different slices and in different planes. Some tips:

 * Change the windowing to make sure the air label doesn't cross the fluid barrier and same for fluid crossing into air.
 * Do not draw wm label over lesions or other wm pathology.
 * Be careful not to draw wm labels over subcortical gm.
 * Be sure to draw some labels at the borders. For example, with the gm label, you will want to draw a label near the border of the wm and near the border of the fluid.
 * The wm.label will also be used for intensity normalization so it is best to spread it out over space. Pick wm near very bright and very dark spots in the white matter. You want a wm label on voxels where there is a big bias field as this will be used to automatically create and apply a control.dat for normalization.

For an example of the amount needed and placement:

{{{
cd /autofs/space/tensor_020/users/hires/I26RH_recon/label/

freeview -v ../mri/parameter_maps/PD.mgz -l air.label -l gm.label -l wm.label -l fluid.label
}}}
Copy the compute_label_vals.csh script to your flash dir and run it there:

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/compute_label_vals.csh /<subjid_hemi_lowres>/mri/flash
}}}
This will create .dat files in the opt_files directory for each label you drew.

== Orient the Volume ==
If you open the orig_noconf.mgz in freeview, you may see that the orientations of the brain (ie. coronal, sagittal, and horizontal) do not correspond to the orientation buttons in freeview. If this is the case, rotate the volume so it corresponds to the correct RAS coordinates.

Aside from being in the correct RAS orientation, you will also want to make sure the slicing isn't so oblique that it would prohibit a good registration with the high res volume or histology. You may need to consult with Jean to check on this.

 . '''Tip:''' Verify which hemisphere you are working with in the demographics spreadsheet so you can make sure you rotate it so the lateral side is in the correct location (right or left).

Save the oriented volume with _rot added to the end (i.e. orig_nonconf_rot.mgz) and be sure to save the transformation matrix (orig_nonconf_rot.mgz.lta) along with it.

== Copy RAS Coordinates to all Volumes & Conform ==
If orientation was necessary, we will have to copy the new orientation parameters to the other volumes using this script:

{{{
/cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/orient.csh
}}}
Copy the script to the flash dir and run it from there after editing the subject name at the top of the script.

This script will concatenate the transformation matrix from the previous step with the transformation matrix necessary to conform the volume (to a 256x256x256 matrix). Doing this will allow us to avoid multiple interpolations. The concatenated transformation matrix will be applied to the orig_noconf.mgz and opt_gw.mgz. Final outputs will be in the mri dir and called orig.mgz and opt_gw.conformed.mgz.

If there are any other volumes that will also need to be rotated and conformed (i.e. to use for wm segmentation), orient & conform them using the commandline below as an example:

{{{
mri_convert -rt cubic -at orig_ras_conf.lta -ns 1   PD.mgz  PD.conformed.mgz
}}}
If orientation was not necessary, the volumes still must be conformed. This can probably be figured out from the scripts but add more instructions here (???).

== Make Surfaces ==
First, make sure to set your {{{SUBJECTS_DIR}}}. This is the parent directory of where your case's recon directory is located.

Run this script to make surfaces (only available in dev):

{{{
recon-all-exvivo -s <subject> -<lr>h -all
}}}
Notes on recon-all-exvivo script:

 * This script mainly creates the brainmask and the opt volume, runs some intensity normalization, and sets up an xopts file that is then passed through the rest of regular recon-all.
 * You must have the following labels drawn to run the script: wm.label, gm.label and fluid.label. The last, air.label, is optional. You do not specify these labels via the command line- anything named as such in your case's label directory will be used.
 * The labels should be spatially distributed to account for the bias field (until we sort this out on the acquisition end, which Bruce really wants to do when we get a 7T scanner back). This is particularly important for the wm.label which is used to create an initial control.dat.
 * The script it calls on to generate the opt files doesn't scale all the intensities to in vivo-ish value (e.g.pallidum). The label_intensities.txt rescales the .gca atlas intensities for these structures so that the aseg is better.
 * The bias field calculation (mri_compute_bias) currently uses flash20 as an input ($bvol). This image was picked arbitrarily, so if flash20 was not collected we could use another volume. This may require editing the recon-all-exvivo script to specify the volume.
 * The -renorm flag picks the voxels out of the volume you specify that are exactly 110 and treats those like they were control points in a control.dat file.
 * As of right now there are no processing differences between running a hires and a lowres exvivo recon (11/5/2017).

== Add Information to Case Status ==
 * The first time a sample is scanned under the pmb irb, please log the date of the scan in '''case_status''' under the '''"scanned under pmb irb?"''' column. Then add a note to the cell that includes the findsession name
  * If  the sample was scanned as a hemi first but then blocked into smaller  pieces, take the date of the whole hemi scan and put it in the '''"scanned under pmb irb?" '''column  for all the small samples. In the note that has the findsession name,  also add in "date of whole hemi scan"  so that people know this was the  date the hemi was scanned
 * In the '''"counted in CR?"''' column, please put an "N" to indicate that this sample was not counted yet in our annual total for the irb.

== Other Notes ==
To use the AFI (flip angle map or B1 map) to correct for incorrect flip angles in the data you can add the -afi flag to the fitparms command and specify the B1 map.

example of a bad opt volume: fv /autofs/cluster/exvivo/I37_rh_lowres/mri/flash/opt_gw2.mgz

== Registering the Low Res Volume to Talairach Volume ==
{{{
cp $FREESURFER_HOME/average/mni305.cor.mgz $SUBJECTS_DIR/<subj_ID>/mri/

cd $SUBJECTS_DIR/<subj_ID>/mri

mri_convert mni305.cor.mgz mni305.cor.mnc

mri_convert orig.mgz orig.mnc

register -rgb mni305.cor.mnc orig.mnc
}}}
When you load the talairach volume, the right hemisphere will actually appear on the left, and the left hemisphere will appear on the right.  It might help to imagine the you are looking at the brain of a person lying in the MR scanner from the perspective of sitting in the console room.

It works pretty much the same as registering a hires volume to low res volume.  Choose certain landmarks to place the tags, using the right mouse button. Start at the anterior commisure and posterior commisure points. Make sure you are placing the tags at the same location in both the volumes and also keep checking all 3 orientations simultaneously in both the volumes.

Changing the intensity of the image (use the pink bar at the bottom with two green sliders) and flipping through different color scales (Gray, Hot, Spect, Red, Green, Blue) helps a lot in placing the tags. Place tags anterior and posterior of corpus callosum, Thalamus. Cerebellum and fourth ventricle are also good landmarks which can be used to line up the two volumes.

You can check the registration at any point using the 'Not Synced'  button on the upper left hand side. Clicking this button makes the two volumes in sync and when you scroll through the slices, you'll have an idea as to how well the volumes are registered and where else you need to place the tags to improve the registration. Click on the button again to turn off the sync and place the required tags. Keep repeating this until you can get the registration as close as possible.

On the left hand side, there are fields to name the tags and transform and to save them. Type in the name of the tags or transform, press 'Enter' and click the corresponding save button.

Something like: tkregister2 --s <subjid>  --targ ../orig.mgz --fstal --?h-only

== Create an ex vivo aseg ==
May 24, 2013- Eugenio finished preparing/packing the software to segment ex vivo data, one hemisphere or whole brain, with or without cerebellum, located here:

{{{
/cluster/exvivo/segmentExVivo/
}}}
=== Usage ===
{{{
segmentExVivo.sh MATLABruntime side cerebellum bag WMvolume OUTPUTvol INPUTvol1 ... INPUTvolN
}}}
__MATLABruntime__: should normally be /autofs/cluster/matlab/8.0/

__side__: which hemisphere there is- 'left','right', or 'both'

__cerebellum__: set to 0 if there is no cerebellum in the image __bag__: set to 0 if there's no bag in the image, to 1 if there is. (If you don't know or you just don't feel like manually specifying, go for 1)

__WMvolume__: volume with approximate white matter mask (i.e. wm.mgz)

__OUTPUTvol__: the output segmentation (i.e. aseg.mgz)

__INPUTvol1__: the input volumes (likely orig.mgz or can give all flips of meflash averages)

__INPUTvolX__: if you have multiple channels (e.g., multiple echoes), you can feed as many images as you want

'''NOTE: '''Assumes that we have a coarse wm.mgz, which it uses for coarse initialization of the registration.

=== Additional Notes ===
- Input can be orig.mgz (synthesized mprage) or set of averages for the different flip angles. You can run both and see which one you like better.

- If you are not happy with the aseg, you can try decreasing the value of REG in the segmentExVivo.sh script. It regularizes the registration of the atlas. If you make it very high, you only allow affine. If you make it zero, the model could fit almost anything. A reason to do this is if the aseg is not quite fitting the brain - decreasing the REG will make it deform to the brain more.

- Also in the segmentExVivo.sh script,  you could change subsample to 4 to make it run much faster so you get an idea of what your results will look like (it will subsample only 1 out of every 4 voxels instead of 1 out of every 2).

- You are not likely to change the MRF in the segmentExVivo.sh script. Increasing it will make the model more limited (if it was set to infinity, all voxels would be set to one label). Decreasing it to zero would have each voxel set to the highest probability at that point. You want something in between so that it is using surrounding voxels to inform its decision on what that voxel should be labeled (i.e. if the voxel has the highest probability to be assigned wm but is surrounded by gm on all sides, it should be assigned as gm)

- Finally, you could run the script setting subsample to 4 so it runs very quickly and then rerun it asking only for the aseg labels and in effect, masking out the bag.

The notes above can be found in Eugenio's readme file here:

{{{
/cluster/exvivo/segmentExVivo/readme.tx
}}}
=== Examples ===
Command to run w/ orig.mgz (synthesized mprage) as input:

{{{
/cluster/exvivo/segmentExVivo/segmentExVivo.sh /autofs/cluster/matlab/8.0/ left 0 1 wm.mgz aseg_orig.mgz orig.mgz
}}}
Command to run w/ set of averages for the different flip angles as input:

{{{
/cluster/exvivo/segmentExVivo/segmentExVivo.sh /autofs/cluster/matlab/8.0/ left 0 1 wm.mgz aseg_mefavg.mgz mef15_avg.mgz mef30_avg.mgz mef5_avg.mgz
}}}
Commands Allison S. and Eugenio used to create the ex vivo aseg on the first case (I27):

{{{
cd /autofs/cluster/p41/tensor/18/users/hires/I27_lh_lowres/mri
fv aseg_orig.mgz orig.mgz
/cluster/exvivo/segmentExVivo/segmentExVivo.sh /autofs/cluster/matlab/8.0/ left 0 1 wm.mgz aseg_orig.mgz orig.mgz

/cluster/exvivo/segmentExVivo/segmentExVivo.sh /autofs/cluster/matlab/8.0/ left 0 1 wm.mgz aseg_mefavg.mgz mef15_avg.mgz mef30_avg.mgz mef5_avg.mgz
}}}
Allison S. ran into an error setting up environmental variables running it on I27. Eugenio replied to Allison S.:

"I ran the volume you were  trying to run and it was OK except for a small part of the cortex... If  you're not satisfied, you could try decreasing the value of REG in the  script which is 2.5 at the moment.

REG value regularizes the  registration of the atlas. If you make it very high, you only allow  affine. If you make it zero, the model could fit almost anything, like a  pineapple :-)"

- Allison M. asked Allison S. what Eugenio did to make it work. May need to add those details here in case someone encounters that same error in the future.

== Version 7 ==
The following are the steps necessary to preprocess and run the recon-all-exvivo script.

The script recon-all-exvivo creates the opt volume, brainmask, runs some intensity normalization, and sets up an xopts file that is then passed through the rest of regular recon-all.

=== Running topup ===
Topup is used for estimating and correcting susceptibility induced distortions and is only applicable if both positive and negative readout images are collected. If topup is applicable to your scans, you can find more information and instructions on using it here:  {{{ /autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/topup_scripts/commands_notes_all.txt }}}

=== Creating Parameter Maps ===
Follow the standard format for creating parameter maps. Make sure you have sourced FreeSurfer.

{{{
ssh launchpad
cd <scan_name>/mri
mkdir parameter_maps
cd flash
pbsubmit -c "mri_ms_fitparms -cubic *.mgz ../parameter_maps"
}}}
=== Rotate to RAS Orientation ===
All the parameter maps must be rotated to the RAS orientation which can be accomplished by manually rotating the scans in freeview. When rotating the scans, make sure to save the lta file and do not resample. An example of the command to apply the rotation can be found below:

{{{
mri_vol2vol --mov flash10.mgz --targ flash20.mgz --reg flash10.mgz.lta --o flash20_rot.mgz
}}}


=== Create Subject Directory ===
To quickly create the directory structure for the ex vivo recon command, run:

{{{
mksubjdirs <subjid>
}}}
Remember to source !FreeSurfer and to set the subjects directory! In addition, copy the rotated parameter maps to the subjid/mri/orig directory before continuing. Note, the file needs to be called flash20*mgz, otherwise the recon script will not find it.

=== Create Labels ===
On the flash20.mgz volume, create wm, gm, air, and fluid labels. If there is no flash20.mgz, the labels can be created on a different volume, but a line in the recon-all-exvivo script will need to be changed. These labels should be distributed uniformly throughout the volume as the wm.label will also be used for intensity normalization. Some additional tips for drawing these labels include:

 * Draw some of the labels around the boundaries. For example, with the gm label, you will want to draw a label near the border of the wm and near the border of the fluid.
 * Be careful to not draw labels over subcortical gray matter
 * Change the windowing to make sure the labels do not cross over to different areas

To do this in freeview, select "new ROI". Draw labels throughout the brain on different slices and in different planes. These labels should be named wm.label, gm.label, air.label, and fluid.label and should be saved under subjid/label which is created in the mksubjdirs command.

Click on the following pictures for examples of the wm, gm, fluid, and air labels.
||Air Label: ||[[attachment:air.label.png|{{attachment:air.label.png|attachment:air.label.png|width="100"}}]] ||
||White Matter Label: ||[[attachment:wm.label.png|{{attachment:wm.label.png|attachment:wm.label.png|width="100"}}]] ||
||Gray Matter Label: ||[[attachment:gm.label.png|{{attachment:gm.label.png|attachment:gm.label.png|width="100"}}]] ||
||Fluid Label: ||[[attachment:fluid.label.png|{{attachment:fluid.label.png|attachment:fluid.label.png|width="100"}}]] ||




=== Run Command ===
The following command is used to run recon-all-exvivo:

{{{
recon-all-exvivo -s <subjid> -<lh/rh> -all
}}}
Some available optional flags include:
||Flag ||Description ||
||-nocerebellum ||use this flag if there is no cerebellum ||
||-noskullstrip ||use this flag to skip the skull strip steps ||
||-notalairach ||use this flag to skip the talairach steps ||




=== Important Notes ===
When quality checking the recon, it's helpful to open the brainmask.mgz and flash20.mgz volume along with the white and pial matter surfaces. Sometimes the brainmask.mgz is slightly cropped compared to the flash20.mgz so check to see if the pial surfaces follow the correct boundary.

To see a recent recon, follow this path: /autofs/space/vault_006/exvivo/I43LH_Bay3_20170817/I43_lh_1mm_recon_MF

To another reference recon, follow this path: /autofs/space/vault_020/users/I41_lh_32chexvivo_150um_01022015/I41_7T_recon

=== Important Files to Check ===
Check orig/opt.mgz to ensure T1 contrast and appropriate masking. Check the brainmask.mgz and the original flash20.mgz with the wm/pial surfaces to ensure the surfaces are accurately following the boundary. Sometimes, the brainmask.mgz is slightly cropped compared to the flash20.mgz which causes the pial surface to be pushed inwards.

=== Common Errors ===
 * Talairach errors (when running mri_ca_normalize or talaraich_avi)- check that the brain was rotated to RAS coordinates. If not, rotate the brain (and labels, if possible) and re-run recon-all-exvivo.
 * Mri_compute_bias failure (when last line in recon-all-exvivo.log reads "LabelToVoxel:  from ScannerRAS not supported yet") - This is caused by a freeview label bug where labels are not saving in the correct orientation. This should be fixed now, but if you encounter it, tell Bruce, Ruopeng and Andrew.

=== Version 7 FAQ ===
 * Was flash20 picked arbitrarily to be the $bvol input for mri_compute_bias? What should one do if flash20 was not collected? - It was picked arbitrarily. You could use another one by changing a few lines in the script.
 * What is the label_intensities.txt file for? - The opt doesn't scale all the intensities to in vivo-ish value (e.g. pallidum). The label_intensities.txt rescales the .gca atlas intensities for these structures so that the aseg is better. Bruce picked these values by drawing ROIs in each structure (using the aseg), then using the mean. Once SAMSEG is running ex vivo recons will not need to use this file.

If you want to run your recon using this file, copy it to where you've set your $SUBJECTS_DIR. You can take this file from a past case (one example is here: /autofs/space/vault_020/users/I41_lh_32chexvivo_150um_01022015/I41_7T_recon/scripts/label_intensities.txt
). 
 * What does the -renorm flag do? -  It picks the voxels out of the volume you  specify that are exactly 110 and treats those like they were control points in a control.dat file.
 * Can you run this without an air.label? For instance, a bay 5 scan that was packed in fomblin. - Bruce says he thinks so, but if not he can fix it.
 * Are there any differences between lowres and hires recons that we should be aware of? Like passing a -hires flag?  - Bruce says not that he can think of.

= Author/s =
AllisonStevens MorganFogarty EmmaBoyd
