#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/MTL-Project.aspx
----
<<BR>>
<<BR>>

'''Index''' <<TableOfContents>>

= Project =
The following processing guidelines apply to the majority of ex-vivo data collected for Bruce Fischl, although the steps detailed here are specifically for the MTL project. For guidelines on data collection for all these projects, see ExvivoDataCollection. For other information on exvivo projects and data processing see ExvivoProjects.

Please be sure that after you transfer and process data that you change the group permissions so others on the project have access to the data:
In addition, make sure to keep notes about which commands you ran so you can retrace your steps if something goes wrong.  This will save you time later! 

NOTE: Any scripts which use mri_convert to apply a transform, or use mri_ms_fitparms to create parameter maps use cubic interpolation as of 09/24/2012.

{{{
/usr/pubsw/bin/setgrp -cp <group>  <top most directory where data is located>
}}}
= High Resolution Scan =
Collect '''single echo''' FLASH data with three flip angles (FA 10, 20, 45) with a resolution of 120um (7T bay5).

== Data Location ==
The main directory is here:

{{{
/autofs/space/rock_004/users/hires
}}}
All data should be symlinked to the main directory.

== Transfer Dicoms from Bourget ==
''(Takes hours sometimes depending on resolution, number of runs)''

Before transferring the dicoms, create a directory for your subject's data in one of the hires partitions that still has space (i.e. /cluster/exvivo):

{{{
mkdir <subjid_hemi_structure>
}}}
Create a link between the directory you created and the main hires directory:

{{{
cd /autofs/space/rock_004/users/hires/<subjid>
ln -s </location/of/subjid_hemi_structure> .
}}}
'''Note:''' If this brain has never been scanned before, you will have to first create a main subject directory for that brain that lists just the subject ID within rock/4/users/hires. For example, /autofs/space/rock_004/users/hires/I34. Within this main subject directory, directories for each scan session done with this brain are linked.

Use findsession to locate the dicoms on BOURGET and then copy it to the directory you created.

{{{
findsession <name you used to register subject on scanner>
cd /autofs/space/rock_004/users/hires/<subjid>/<subjid_hemi_structure>
cp -r <directory given by findsession> .
}}}
Once the data has finished copying, rename the folder created 'dicom'. For example:

{{{
mv TrioTim-18001-20071025-182700-785000 dicom
}}}
== Unpack Dicoms ==
''(Finishes fairly quickly)''

Login to '''seychelles''' or '''launchpad''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd  /location/of/subjid_hemi_structure/dicom
pbsubmit -f -m <your username> -q captain -l nodes=1:opteron -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
'''Note''': -q captain -l nodes=1:opteron is only used in seychelles; launchpad won't recognize those commands

== Convert Dicoms to mgz Files ==
''(Finishes fairly quickly)''

After the dicoms are unpacked, we need to convert them to .mgz files. The script used to do this will put the .mgz files in a directory you need to create first ('''do not create directories or open files in seychelles; do this step in a terminal window not logged into either of those'''):

{{{
cd  /location/of/subjid_hemi_structure  (should be one dir above the dicom dir)
mkdir -p mri/flash
}}}
There are different scripts you could use to convert dicoms to .mgz files.  The simplest of these scripts for single flip angle data is located here:

{{{
/autofs/space/rock_004/users/hires/scripts/convert_dicoms.csh
}}}
This script allows you to just enter the run numbers from the scan.log at the top, then all the .mgz files will be named accordingly.   If you have multiple flip angles, just copy  the  command in the script and edit for all other flip angles.  The script looks like this:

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
== Average the Runs ==
''(Takes hours sometimes depending on resolution, number of runs)''

After all dicoms have been converted to .mgz files, we will average all the runs. The runs [i.e. flash20_mtl_120um_run6.mgz] are now located in your flash directory.

{{{
cd  ../mri/flash
}}}
'''''For high resolution data:'''''

Copy this script to your flash directory:

{{{
/autofs/space/rock_004/users/hires/scripts/avg_runs.csh
}}}
The script will look like this:

{{{
pbsubmit -q captain -l nodes=1:opteron -c "mri_motion_correct2 -o flash20_mtl_120um_avg.mgz -wild flash20_mtl_120um_run*.mgz"
}}}
Edit the script for the correct flip angles, region of interest, and resolution (as described above).  If you need to average the runs for multiple flip angles, just copy  the command in the script and edit for all other flip angles. If you are  working with multiecho data, see convert_mef_sol.csh.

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
pbsubmit -c "mri_ms_fitparms flash*avg.mgz ../parameter_maps"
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

Open the average volume with orient_mri or freeview to rotate it. Freeview is prefered if you perform any rotations that are less than 90 degrees since it saves an registration matrix.  If you use Freeview, when you save the rotated volume, although it appears to be cut off, it will not be cut off when you save it. Updating it on the fly within Freeview is costly, so it was designed this way to keep it fast.

{{{
cd  /location/of/subjid_hemi_structure/mri/flash
orient_mri --volume flash_MT_150um_avg.mgz
}}}
See the [[orient_mri|orient_mri wiki page]] for directions on its use. Save the oriented volume with _ras added to the end (i.e. flash_MT_150um_avg_ras.mgz) within the flash directory.

'''Note:''' orient_mri in freesurfer dev seems to have problems, so use freesurfer stable orient_mri instead.

== Making Labels ==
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

== Register High Res Volume to Low Res Volume ==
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

== Intensity Normalize a High Res Volume ==
In some cases, you may need to add control points to the white matter in order to make the wm intensity values more uniform depending on what project the case will be used for. Follow the directions below if this is needed.

Open the volume in scuba or freeview:

{{{
freeview -v flash_MT_150um_avg.mgz
}}}
In Freeview, go to File > New Point Set and choose control points. Left click to add control points well into the white matter on every other slice. Be careful not to put any on subcortical structures. Save control points as control.dat in flash dir. (For scuba, choose Markers from the Tool Panel and set the limit to 1,000. Middle click to place control points.) Then run:

{{{
mri_normalize -sigma 30 -noconform -fonly control.dat -n 1 -no1d flash20_MT_100um_avg_ras.mgz flash20_MT_100um_avg_ras_norm.mgz
}}}
= Low Resolution Scan =
Collect '''multi echo''' (8 echoes) FLASH 1mm isotropic data for flip angles of 30, 25, 20, 15, 10 and 5 degrees (1.5T bay2).

== Data Location ==
The recon directory is here:

{{{
/autofs/space/rock_004/users/hires/recons
}}}
All low res scans should be symlinked to the recon directory '''and''' the subject's dir in the main directory (rock/4).

== Transfer Dicoms from Bourget ==
Before transferring the dicoms, create a directory for your subject's data in one of the recon partitions that still has space (i.e. /cluster/con/6/users/hires):

{{{
mksubjdirs  <subjid_hemi_recon> (this command makes all the relevant freesurfer directories i.e. mri, surf, etc.)
cd <subjid_hemi_recon>/mri
mkdir flash
}}}
Locate dicoms on BOURGET and copy them to the subject's recon directory.

{{{
findsession <name you used to register subject on scanner>
cd /autofs/space/rock_004/users/hires/recons/<subjid_hemi_recon>
cp -r <directory given by findsession> .
}}}
Rename the transferred dicom directory to 'dicom', for example:

{{{
mv TrioTim-18001-20071025-182700-785000  dicom
}}}
Create a link between the directory you created and the recon directory. Also create a link between the directory you created and the main directory for this hemi that is in rock/4/users/hires.

{{{
cd /autofs/space/rock_004/users/hires/recons
ln -s /location/of/<subjid_hemi_recon> .
cd /autofs/space/rock_004/users/hires/<subjid_hemi>
ln -s /location/of/<subjid_hemi_recon> .
}}}
'''Note:''' If this brain has never been scanned before, you will have to first create a main subject directory for that brain that lists just the subject ID and hemisphere (<subjid_hemi>) within rock/4/users/hires. For example, /autofs/space/rock_004/users/hires/I34. Within this main subject directory, directories for each scan session done with this brain are linked.

== Unpack Dicoms ==
Login to '''seychelles''' or '''launchpad''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd /location/of/<subjid_hemi_recon>/mri/dicom
pbsubmit -f -m <your username> -q captain -l nodes=1:opteron -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
'''Note''': -q captain -l nodes=1:opteron is only used in seychelles; launchpad won't recognize those commands

== Convert Dicoms to mgz Files ==
After the dicoms are unpacked, we need to convert them to .mgz files.

Copy the convert_dicoms script from the scripts dir in the main directory to this subject's dicom directory ('''do not create directories or open files in seychelles; do this in a terminal window not logged into either of those'''):

{{{
cp /autofs/space/rock_004/users/hires/scripts/convert_lowresdicoms.csh  /location/of/<subjid_hemi_recon>/dicom
}}}
The script will look like this:

{{{
foreach e (0 1 2 3 4 5 6 7)
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000002-000001.dcm  ../mri/flash/mef30_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000003-000001.dcm  ../mri/flash/mef25_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000004-000001.dcm  ../mri/flash/mef20_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000005-000001.dcm  ../mri/flash/mef15_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000006-000001.dcm  ../mri/flash/mef10_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000007-000001.dcm  ../mri/flash/mef5_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000008-000001.dcm  ../mri/flash/mef30_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000009-000001.dcm  ../mri/flash/mef25_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000010-000001.dcm  ../mri/flash/mef20_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000011-000001.dcm  ../mri/flash/mef15_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000012-000001.dcm  ../mri/flash/mef10_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000013-000001.dcm  ../mri/flash/mef5_run2_echo${e}.mgz" ; sleep 40
end
}}}
Edit the script to apply to this subject. Change the echo numbers [i.e. (0 1 2 3 4 5 6 7)]. You will know the echo #s from your scan protocol (sometimes it is in the name of the scan). For the numbers in the script, always start with 0 such as in the example above which was an 8 echo scan. Change the flip angles [i.e. the "30" in mef30] so you have a list of flip angles used for each run. And add/delete a set of runs [run1, run2, etc.] for the amount of runs you did (see scan.log). Then run the script from your dicom directory in '''seychelles''' or '''launchpad'''.

{{{
./convert_lowresdicoms.csh
}}}
This will take awhile to submit the jobs.

== Average the Echoes for each Flip Angle ==
After all dicoms have been converted to .mgz files, we will average all the echoes for each flip angle. The echoes [i.e. mef5_run2_echo6.mgz] are now located in your flash directory.

{{{
cd  ../mri/flash
}}}
In this dir you should see something like this for each flip angle (below is an example for flip angle 10):

{{{
mef10_run1_echo1.mgz     mef10_run2_echo1.mgz
mef10_run1_echo2.mgz     mef10_run2_echo2.mgz
mef10_run1_echo3.mgz     mef10_run2_echo3.mgz
mef10_run1_echo4.mgz     mef10_run2_echo4.mgz
mef10_run1_echo5.mgz     mef10_run2_echo5.mgz
mef10_run1_echo6.mgz     mef10_run2_echo6.mgz
mef10_run1_echo7.mgz     mef10_run2_echo7.mgz
}}}
'''''For multiple flip angle and low resolution data:'''''

If you scanned multiple flip angles at low resolution, you will want to copy the following script to your flash directory:

{{{
cp  /autofs/space/rock_004/users/hires/scripts/avg_runs_perFA.csh  /location/of/<subjid_hemi_recon>/mri/flash
}}}
The script looks like this:

{{{
foreach fa (5 10 15 20 25 30)
pbsubmit  -c "mri_average -noconform mef${fa}_run*_echo*.mgz  mef${fa}_avg.mgz"; sleep 100
end
}}}
Note: To compute the root mean square (rms) of the echoes rather than the average, add the flag -sqr

Run the script from your flash directory in '''seychelles''' or '''launchpad'''.

{{{
./avg_runs_perFA.csh
}}}
Note: You can use mri_info on each run to find out the flip angle, if needed.

This script will create output files in the flash directory that end with '_avg.mgz' for each flip angle (i.e. mef30_avg.mgz).

We average the echoes within a run and the runs for each flip angle (ranging from 5 to 30).  We do not average across flip angles. When we change the orientation later, we are orienting only the average of each flip angle.

Once the averages have been made, you want to load each average freeview to check for any problems (artifacts, bad contrast, phase runs that shouldn't have been included). Any flip angle that has a problem could be excluded. Flip Angles with good contrast between wm and gm with no artifacts may be used to get the orig volume. It is also a good idea to look at the individual runs and echoes of each flip angle and exclude any of those if necessary.

{{{
freeview -v mef30_avg.mgz mef25_avg.mgz mef20_avg.mgz mef15_avg.mgz mef10_avg.mgz mef5_avg.mgz
}}}
Copy the mef${fa}_avg.mgz files from the flash dir to the mri dir so they can be used for making surfaces (we make copies because they will be reoriented and conformed later on):

{{{
cd <subjid_hemi_recon>/mri/flash
cp  mef??_avg.mgz ../   {*Note: ?? is for 2 digits [30] and ? is for 5}
cp mef?_avg.mgz ../
}}}
== Make Parameter Map for Averaged Volumes ==
Make parameter maps for the averaged volumes (uses averages to create T1 and PD maps and aligns images) in the subjects' mri/flash dir in '''launchpad''':

'''Note:''' Alternatively, you can ssh into '''icepuff1''' to make parameter maps.

{{{
cd <subjid_hemi_recon>/mri
mkdir parameter_maps
cd flash
pbsubmit -c "mri_ms_fitparms mef*avg.mgz ../parameter_maps"
}}}
'''Note: This command will not create a T2* volume which is required for Bruce's scripts. We are still comparing Bruce's scripts to this original method to see if it makes a difference. We will update this wiki with info on how to run those scripts once that is done. In order to create a T2*, you must call the echoes individually when submitting them to mri_ms_fitparms.'''

This will create:

{{{
flash10.lta  flash15.mgz  flash25.lta  flash30.mgz  PD.mgz
flash10.mgz  flash20.lta  flash25.mgz  flash5.lta   sse.mgz
flash15.lta  flash20.mgz  flash30.lta  flash5.mgz   T1.mgz
}}}
Often the PD.mgz has better wm/gm contrast than the mef scans and can be used as the orig. (Note: to do mri_ms_fitparms without the motion correct use -n 0 in your command which you should do if you used robust_register on the individual echoes for motion correction). '''Tip:''' It's a good idea to take a look at the sse.mgz and compare it to past scans. It is a measure of the error in the fitting of the parameter maps and you shouldn't be able to see much anatomical structure in it.

Change the group permissions so others on the project have access to the data (should do this also when done with all processing):

{{{
cd /autofs/space/rock_004/users/hires/recon
/usr/pubsw/bin/setgrp -c <group> <subjid_hemi_recon>
}}}
== Choose Orig Volume ==
The orig.mgz is used to make surfaces and is registered to the hires in order to superimpose the highres label onto the lowres surfaces. Please read the below carefully.

For the orig.mgz, you want to choose a volume with even wm intensities and good gm/wm contrast. Look at the parameter map volumes (<subjid_hemi_recon>/mri/parameter_maps) as well as the mef{fa}_avg.mgz volumes in the mri dir to find a volume with even wm intensities and good wm and gm contrast. You may want to try out a few different volumes in the {{{kvlThresholdImage}}} tool to see which combination of volumes will give the best wm segmentation. You can skip to [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoRecons#SegmentWhiteMatter|those]] instructions but be sure to come back here to follow the steps on orienting and conforming the orig and any other volumes you are using in the threshold step. Then run the {{{kvlThresholdImage}}} tool on the conformed volumes and follow the rest of the Segment White Matter steps to get the ''conformed'' wm segmentation '''BEFORE''' making any edits to the wm. If you make surfaces with a non-conformed wm, you'll have to redo all of these steps.

Once you have settled on a volume, make a copy called orig.mgz:

{{{
cp <volume choosing as orig> <subjid_hemi_recon>/mri/orig.mgz
}}}
Once the volume is chosen and copied to orig.mgz, document what volume was used for the orig.mgz in  the text document, NOTES

Niranjini has this step in her notes but Bruce said we would never average across the flips. This is here just for historical reasons: If you choose the average volumes, average the flip angles (5 through 30) to make orig.mgz.

{{{
pbsubmit -q captain -l nodes=1:opteron -c "mri_average -noconform mef5_avg.mgz  mef10_avg.mgz mef15_avg.mgz mef20_avg.mgz mef25_avg.mgz mef30_avg.mgz orig.mgz"
}}}
The tag -noconform must be used whenever working with the averages before they are oriented.

== Orient the Volume ==
If you open the orig.mgz in tkmedit, you may see that the orientations of the brain (ie. coronal, sagittal, and horizontal) do not correspond to the orientation buttons in tkmedit. If this is the case, we need to change these orientations so they correspond to the correct RAS coordinates.

Open the volume with orient_mri. '''Note''': if you are making rotations that are less than 90 degree angles, do so in freeview so the registration matrix is saved. If you want the orig to match up to the MTL scan to make highres to lowres registration easier in the future, it is best to do that rotation now before creating the wm.mgz.  If you use Freeview, when you save the rotated volume, although it appears to be cut off, it will not be cut off when you save it. Updating it on the fly within Freeview is costly, so it was designed this way to keep it fast.

{{{
orient_mri --volume orig.mgz
}}}
See the [[orient_mri|orient_mri wiki page]] for directions on its use. Save the oriented volume with _ras added to the end (i.e. orig_ras.mgz).

Note: Make sure you check which hemisphere you are looking at in the demographics spreadsheet so you can make sure you rotate it so that hemi is in the correct location (right or left).

== Copy RAS Coordinates to all Volumes ==
If orientation was necessary, we will have to copy the new orientation parameters to the other volumes using this script:

{{{
cp /autofs/space/rock_004/users/hires/scripts/copy_ras_params.csh  <subjid_hemi_recon>/mri
}}}
The script will look like this:

{{{
#Copies new RAS oriented orig to each FA volume and renames it blah_ras.mgz. And then conforms it to 256 256 256 matrix and renames them all blah_ras_conf.mgz
foreach fa (5 10 15 20 25 30)
mri_copy_params mef${fa}_avg.mgz orig_ras.mgz mef${fa}_avg_ras.mgz
mri_convert -c  mef${fa}_avg_ras.mgz  mef${fa}_avg_ras_conf.mgz
end

#No longer need the non-conformed oriented averages so remove them and rename the conformed ones blah_avg.mgz
rm mef??_avg_ras.mgz
rm mef?_avg_ras.mgz

foreach fa (5 10 15 20 25 30)
mv mef${fa}_avg_ras_conf.mgz mef${fa}_avg.mgz
end

#Conforms orig that was oriented into 256 256 256 matrix now that we are done copying it.
mri_convert -c  orig_ras.mgz  orig.mgz
mv orig_ras.mgz orig_ras_noconf.mgz
}}}
Edit the script if necessary. This script will copy the new RAS oriented orig information to each FA volume and then conform them and the orig to 256x256x256 matrix. Output will be orig.mgz and the orig_ras.mgz will be renamed orig_ras_noconf.mgz to indicate it is the oriented but nonconformed version.

{{{
./copy_ras_params.csh
}}}
If you did not need to orient the orig.mgz in the earlier step, you do not need to run the mri_copy_params steps in the script but you do need to run the mri_convert steps. Change the script so it looks like this:

{{{
#Conforms mef scans to 256 256 256 matrix and renames them all blah_conf.mgz
foreach fa (5 10 15 20 25 30)
mri_convert -c  mef${fa}_avg.mgz  mef${fa}_avg_conf.mgz
end

#No longer need the non-conformed oriented averages so remove them and rename the conformed ones blah_avg.mgz
rm mef??_avg.mgz
rm mef?_avg.mgz

foreach fa (5 10 15 20 25 30)
mv mef${fa}_avg_conf.mgz mef${fa}_avg.mgz
end

#Conforms orig that was oriented into 256 256 256 matrix now that we are done copying it.
cp orig.mgz orig_noconf.mgz
mri_convert -c  orig_noconf.mgz  orig.mgz
}}}
== Segment White Matter ==
This  is the most difficult step and it can be very time consuming. You might  spend a lot of time trying out the different methods described below to  see what will work best with the scan you have. The various outputs  that come from these methods can be tweaked either by changing  thresholds within the method or by adding control points and changing  the intensity values in your scan. No segmentation will be perfect and  will likely require a lot of manual intervention (you will have to fill  in '''all''' the subcortical structures and will have to probably erase  many voxels surrounding the wm that are included in error). Do the best  you can to get the right balance of not too many incorrect voxels being  left in the segmentation and not too many correct voxels being left  out. All of these methods work well if the wm and gm are ''each''  uniform in intensity all throughout the brain and if wm and gm have  intensity values that are very different from each other throughout the  brain (which is why control points can help). Keep in mind that large  missing sections can be filled in easily by drawing a circle around it  and using the fill method.

=== Option #1 (Koen's Tools): ===
Koen  has created a GUI to help you view the segmentation as you are creating  it. It also allows you to use intensity information from several  different scans to find a good gm/wm threshold. This is currently the  best segmentation method we have although that does not mean it will be  perfect or that the other methods below might not work better on your  case.

<<BR>> <<BR>>'''Threshold Out Noise'''<<BR>>  The first step is to threshold out structures that are not of any  interest (air, plp, bag, etc.) and thus create a mask consisting of only  the tissue classes you want to segment. By loading multiple volumes,  you can interactively define threshold values on one volume and apply  the resulting mask on another volume.

Choose the  volume(s) where plp, bag, and air are a different contrast from brain.  It's okay if there is not a lot of contrast between wm and gm. In the  past, flash30.mgz from parameter_maps has worked well. The orig.mgz will  be used as the volume to create the mask from (to be used for  segmentation later).  Once the volume is chosen, document which volume was chosen as the threshold volume and which threshold values were used in the text document, NOTES, especially since you will need to redo this step with the conformed volumes if they hae not already been conformed.

{{{
cd <subjid_hemi_recon>/mri
kvlThresholdImage  orig.mgz  /path/to/second_volume.mgz
}}}
Where it says '''Image to mask''', choose the orig volume. Where it says '''Image to threshold''', choose the other volume you loaded. Use the scroll bar to change the '''Lower threshold''' and '''Upper threshold''' until you see a purple overlay covering all the stuff that you do not want (you do not want to cover gm or wm).

 * Use the '''View''' section to choose whether you see all planes or just one.

 * You  can scroll through the slices using the scroll bars at the top right of  the screen in order to see how much you are masking out on the other  slices.
 * Check where it says '''Show inverse mask''' to see the actual mask that will be created. This will show everything that you will keep for the segmentation step.

 * You can change the '''Overlay opacity'''  to see the volume underneath. The lower threshold is originally set to  the minimum intensity value in the image (0) and the upper threshold  defaults to the maximum intensity value. Whatever is covered by the  overlay will be set to an intensity value of zero in the masked image.

Pressing  the '''Mask image''' button will write out a file called "*_masked.mgz" (in this  case orig_masked.mgz). This file will be the one you want to segment  with in the next step (kvlEMSegment). (You can also choose to press the '''Write mask''' button to get a mask.mgz volume of just the mask and not the volume with noise masked out.)

<<BR>> <<BR>>'''Segment WM'''<<BR>>  The second step is to actually segment the wm from the gm. This  will  classify tissues using an automatically estimated Gaussian mixture and  polynomial MR bias field model. You would use this command from the  directory where the masked volume is:

{{{
kvlEMSegment  orig_masked.mgz  numberOfGaussians  biasFieldOrder  downSamplingFactor
}}}
 * numberOfGaussians = number of tissue classes. (You can try 2 for wm and gm or 3 for wm, gm, and CSF/plp.)
 * biasFieldOrder  = a number between 4 and 8. (The higher the #, the higher the spatial  frequencies in MR inhomogeneities the method tries to compensate for.)
 * downSamplingFactor  a number between 1 and 4. (The higher the #, the less voxels the method  uses to estimate the model parameters: this speeds up computation time  but possible at a loss of segmentation accuracy. For example, when set  to 4 this tells the algorithm to only consider every 4th voxel in the  x-, y-, and z-directions for calculating the model parameters, speeding  the computations up by a factor of 4^3 = 64.)

The suggested values to start with are:

{{{
kvlEMSegment  orig_masked.mgz 2 4 4
}}}
**Every  case is different so it is worth playing around with the different  values above if you are unhappy with the segmentation (definitely try  using 3 different tissue classes and/or a down sampling factor of 1 to  see if it improves your segmentation).

<<BR>> <<BR>>'''View Segmentation Results'''<<BR>> Results are written out as '''crispPosterior_classX.mgz''',  one for each class (with 0 being wm and 1 being gm). To see the result  of the automated segmentation overlaid on the original MR image, you can  use Koen's viewer:

{{{
kvlViewImage  orig_masked.mgz  crispPosterior_class0.mgz
}}}
Or  if you have several wm segmentations you would like to view at the same  time to see which is better, you can do this in freeview:

{{{
freeview -v orig.mgz  wm_file1.mgz:colormap=heatscale  wm_file2.mgz:colormap=jet
}}}

'''Note:'''Sometimes '''crispPosterior_classX.mgz''' volumes can be reversed i.e. 0 might appear as gm and 1 as wm. Koen says the reversing of the class assignments is not a problem in itself - essentially the algorithm fits two bumps to the histogram and doesn't know anything about what they really mean. As long as the segmentations look usable, you can go ahead and use the wm segmentation. Let Koen know if you notice anything strange with the segmentations.

If  you are not satisfied with the segmentation, you can tweak the  thresholds in the kvlThresholdImage step or try out different parameters  in the kvlEMSegment step. If you still do not feel you are getting a  good segmentation, try out some of the optional tips for improving it  described below in the '''Optional''' section. '''Note''': It may be  worth running the pretess script below even if you are happy with the  segmentation - it will probably add in some wm voxels and cut down on  some editing.

When you are happy with the  segmentation you have, rename crispPosterior_class0.mgz to wm_init.mgz.  You can now move on to the Editing WM Volume step.  (Consider erasing  all the files Koen's tools create that aren't needed...)

(For additional white matter segmentation options see bottom of the wiki.)

== Optional (to get better segmentation before editing) ==
'''If you can't get a good segmentation, try out some of the suggestions below.'''

=== Add Control Points ===
You want the white matter to look uniform in intensity and for there to be good white matter/grey matter contrast. If there are any areas that are not uniform, open the orig volume in tkmedit and add control points throughout white matter at least 1 voxel away from the border. These will be saved as tmp/control.dat (make sure you have a tmp dir created and if you are using freeview, it will save them in the dir you are in). If you would like to use the wm.mgz (or wm_init.mgz) to see what areas are left out of the segmentation and therefore may need control points, be sure to load the wm.mgz as the aux volume and not the main volume if using tkmedit (bug in tkmedit won't let you choose control points if in main). Do not put control points in subcortical structures because the intensity values in these structures are very different from wm and by adding control points in them, you will also be raising the intensity values of the nearby wm by a ratio of 110/values where you put the control points making that wm not uniform with the rest of the wm.

After control points are added, mri_normalize is run in the script below to set the area surrounding your control points to 110. If there are any areas not at this intensity value, those would be the voxels you would want to add more control points to.

{{{
cp /autofs/space/rock_004/users/hires/scripts/preprocess.csh <subjid_hemi_recon>/scripts
}}}
The script will normalize the volume using those control points and will create a brain.mgz, T1.mgz and brain_mask.mgz. Here is what it looks like:

{{{
set echo=1

cd ../mri
mkdir nu

mri_convert orig.mgz nu/nu0.mnc
cd nu
nu_correct -clobber nu0.mnc nu1.mnc
nu_correct -clobber nu1.mnc nu2.mnc
nu_correct -clobber nu2.mnc nu3.mnc
nu_correct -clobber nu3.mnc nu4.mnc
mri_convert nu4.mnc nu.mgz


cd ../

foreach s (1 2 3 4 5 6 7 8 9 10)
mri_normalize -sigma 10 -fonly ../tmp/control.dat ../mri/nu/nu.mgz ../mri/brain.mgz
#changed /mri/nu to /mri/nu.mgz#
cp ../mri/brain.mgz ../mri/T1.mgz
cp ../mri/brain.mgz ../mri/brain_mask.mgz

end
}}}
The script is written so as to be run from your scripts dir. cd into that directory and:

{{{
./preprocess.csh
}}}
After this finishes, try doing one of the wm segmentation methods above this time using the T1.mgz. Once you are satisfied with the segmentation, move on to the Editing WM Volume step below.

*Tip: The matlab segmentation script could be used to help you see what areas of the wm may need control points (the areas not within the normal wm range being segmented by the script).

=== Use mri_pretess ===
This script can be used to fix pathological configurations from the wm.mgz (like wm voxels touching only at the corner). mri_pretess is run later on while making surfaces as well but this script might be worth running if you are having trouble getting a good segmentation. It will not likely fill in huge gaps but might fill in smaller ones. You can find the script here:

{{{
/autofs/space/rock_004/users/hires/scripts/mri_pretess_loop.csh
}}}
This is what the script does (it assumes you are running it from the subject's scripts dir):

{{{
cd ../mri

set dir = `pwd`

#Makes back up of original wm by calling it "before pretess"
cp $dir/wm.mgz $dir/wm_before_pretess.mgz

#Uses pretess command from Bruce's directory
cd /autofs/homes/004/fischl/dev/mri_mc/

#For every iteration, adds voxels to areas where voxels are connected on a diagonal. Uses brain.mgz as reference and saves new wm output as wm_fixed. Then copies wm_fixed to wm.mgz
foreach x (1 2 3 4 5 6 7 8 9 10)

#wm.mgz is filledvol; brain.mgz is normvol; wm_fixed.mgz is output
mri_pretess $dir/wm.mgz wm $dir/brain.mgz $dir/wm_fixed.mgz

cp $dir/wm_fixed.mgz $dir/wm.mgz

end
}}}
If you do not have a brain.mgz from running the normalization script described above, you can make a copy of the orig.mgz and call it brain.mgz. Also, it is looking for a wm.mgz so if you only have wm_init.mgz, make sure to change the script or make a copy to wm.mgz. You can see if this script improves your segmentation after your first segmentation attempt or even after you've improved the segmentation by adding control points.

== Edit WM Volume ==
When editing wm, save the edits as wm_edit.mgz.  To do this, open wm_init.mgz as shown below and make a few edits and save as wm_edit.mgz, from this step forward only make edits to wm_edit.mgz (wm_init.mgz is used as an intermediate step in case we ever need to go back and look at wm segmentation).  When you are done making edits copy wm_edit.mgz to wm.mgz which will be used to create surfaces.

{{{
tkmedit -f orig.mgz -aux wm_init.mgz
}}}
or

{{{
freeview -v orig.mgz  wm_init.mgz:colormap=heatscale
}}}
'''Note''': Must change brush value to 255 when wm_init.mgz is highlighted in order to be able to add voxels to an overlay in freeview.

Depending on what segmentation script you used, edit the wm.mgz (seg.m script) or wm_init_tmp.mgz (EM segmentation script) or wm_init.mgz (Koen's tools). Fill in ventricles (look at orig volume to see the borders of these subcortical structures), accumbens, caudate, vessels, putamen, pallidum, thalamus, ventralDC, lesions, hypointensities, and basal ganglia. Connect the temporal lobe if necessary. Remove the cerebellum if there is any. Hippocampus, the ventricle above hippocampus, and amygdala should '''not''' be filled in (they are too much trouble and don't matter because they do not cause topological problems). For an example of what needs to be filled in, look at the in vivo example, bert. Check the different views (sagittal, coronal, transversal) to see where connections need to be made. Shift+Middle click will fill in anything that is within an enclosed circle. Erase any gm or extraneous voxels and anything being labeled as wm that is not wm.

== Make Surfaces ==
Run this script to make surfaces:

{{{
cp /autofs/space/rock_004/users/hires/scripts/exv_surf_bruce.csh  subjid_hemi_recon/scripts
subjid_hemi_recon/scripts/exv_surf_bruce.csh >>& exv_surf_bruce.log
}}}
It can be run from any directory but you must change the subject information at the top of the script to apply to your subject. '''Important''': The script requires the existence of brain.mgz. If you ran the preprocess script (because you added control points), you will have a brain.mgz.. Otherwise, link the brain.mgz to the orig.mgz:

{{{
ln -s orig.mgz brain.mgz
}}}
The script includes the following commands:

{{{
*Fixes pathological configurations in the wm.mgz; output is wm_pretess.mgz:
mri_pretess wm.mgz wm brain.mgz wm_pretess.mgz

*Output is filled.mgz. Change -findrhv to -findlhv if running this on a left hemisphere.
mri_fill -fillonly -findrhv wm_pretess.mgz filled.mgz

*Change to 127 if rh; 255 if lh
mri_tessellate filled.mgz 127 ?h.orig
cp ?h.orig ?h.orig.nofix
mris_smooth ?h.orig ?h.smoothwm

*Inflates surface.
mris_inflate ?h.smoothwm ?h.inflated
cp ?h.inflated ?h.inflated.nofix

*Output is spherical surface, ?h.qsphere
mris_sphere -w 0 -inflate -in 200 -q ?h.inflated ?h.qsphere

*
mris_fix_topology -mgz <subj> ?h

*Counts number of errors after topology is fixed. Want it to be zero. Still goes on if not zero but Bruce may have problems later if it is not zero.
mris_euler_number ?h.orig

*Smoothes tessellation of surface. We run this again since mris_fix_topology has fixed the errors and corrected the surfaces
mris_smooth ?h.orig ?h.smoothwm

*we run this again after mris_fix_topology
mris_inflate ?h.smoothwm ?h.inflated

**Use either mris_make_surfaces or mris_exvivo_surfaces. Can only use mris_exvivo_surfaces if have mef5 and mef30. If don't have, use mris_make_surfaces.
mris_make_surfaces -w 0 -mgz -noaparc -noaseg <subj> ?h
mris_exvivo_surfaces -mgz -W 0 -flash30 mef30_avg -flash5 mef5_avg <subj> ?h

*Creates ?h.sphere; registers surfaces to atlas; makes cortical parcellation and stats
recon-all -cortribbon -sphere -surfreg -cortparc -parcstats -subjid <subj> -hemi ?h -noaseg
}}}
For Historical Purposes:

{{{
/autofs/space/rock_004/users/hires/scripts/exv_surf_jini.csh
}}}
Niranjini has a slightly different script for making surfaces. They are mostly the same but Bruce's uses mri_pretess and uses different options for the mri-fill command than Niranjini's uses. The one other difference is that Bruce includes the -noaseg flag with recon-all which is necessary otherwise it will fail when it attempts to make an aseg. I would suggest using Bruce's script.

Differences:

{{{
*Use when scan whole brain, it takes midpoint coordinates from corpus callosum, pons, rh and lh to separate hemispheres (gives them different intensity levels). -C gives the Talairach coords of the seed for the corpus callosum. -P gives coords for pons. -lh coords of wm seed for lh. -rh coords for wm seed for rh.

mri_fill -C -1 -25 15 -P 0 -18 -24 -rh 24 -24 28 -lh -28 -17 35 wm.mgz filled.mgz
}}}
== Check the Surfaces ==
Open your results in tkmedit to make sure the surfaces accurately follow the gm/wm border in the orig.mgz:

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons
tkmedit <subjid_hemi_recon> orig.mgz ?h.white -aux wm.mgz
}}}
Replace ? with 'r' or 'l' depending on the hemisphere. Turn off the white surface (Main Surface) - the orig surface is likely to be the most accurate.

Or if using freeview:

{{{
cd <subjid_hemi_recon>/mri
freeview -v orig.mgz wm.mgz -f ../surf/?h.white:edgecolor=blue ../surf/?h.pial:edgecolor=red
}}}
== Other Notes ==
To use the AFI (flip angle map or B1 map) to correct for incorrect flip angles in the data you can add the -afi flag to the fitparms command and specify the B1 map.

example of a bad opt volume:
fv /autofs/cluster/exvivo/I37_rh_lowres/mri/flash/opt_gw2.mgz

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

=== Option #2 (Xiao's Method): ===
==== Segment with mri_ms_EM ====
Xiao's  script works in a similar manner to Koen's tools however there is no  GUI. You can play around with the threshold values quite easily though  and you may find that it is easier to be conservative labeling wm with  this script.

Edit the script below so it refers to the hemi you are working on:

{{{
cp /autofs/space/rock_004/users/hires/scripts/run_EMseg_one.csh <subjid_hemi_recon>/scripts
cd scripts
}}}
The script looks like this:

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons

set s = I24_Rh_recon

set mdir = $SUBJECTS_DIR/$s/mri
set surfdir = $SUBJECTS_DIR/$s/surf

cd $mdir

#Run EM segmentation, output is a synthesized volume EM_combined.mgz
mri_ms_EM -T 200 -R 20 -M 4 -beta 0.1 -noconform $mdir/mef30_avg.mgz $mdir/mef5_avg.mgz $mdir/mef10_avg.mgz $mdir/mef15_avg.mgz $mdir/

#Threshold EM_combined to get initial WM segmentation and brain_mask
mri_extract_largest_CC -T 220 $mdir/EM_combined.mgz $mdir/wm_init_tmp.mgz

#Convert the volumes to COR format
mri_convert -c $mdir/wm_init_tmp.mgz $mdir/wm_init.mgz


echo Please Edit wm_init.mgz to remove cerebellum and correct errors
}}}
With  mri_ms_EM, the -T flag sets the background noise threshold so in the  above example, anything with an intensity of 200 or less will be  considered noise and not white matter. Hover over wm voxels in your  input volume to find what intensity values are less than wm and adjust  the threshold accordingly. (This same threshold should also be adjusted  for the second step, mri_extract_largest_CC). -R is the number of  iterations/rotations (10 is good as well although the example says 20).  -M is the number of classes which is set to 4 for exvivo since we have  1) white matter 2) grey matter 3) formalin/plp and 4) noise.

For  mri_extract_largest_CC, adjust the -T flag to a different threshold if  you are not satisfied with your initial segmentation (this step only  takes a minute or two to run). Note that this command is taking its  intensity values from the EM_combined.mgz volume that was created from  the mri_ms_EM step.

View the wm_init.mgz over the  orig.mgz to see if you are satisfied with the segmentation. If not,  play around with the thresholds in the script above. If you still do not  feel you are getting a good segmentation, try out some of the optional  tips for improving it described below in the '''Optional''' section.

If you have several brains to segment, you can run the above script on all of them using this script:

{{{
/autofs/space/rock_004/users/hires/scripts/run_EM_all.csh <subjid_hemi_recon>/scripts/run_EMseg_all.csh
}}}
Once happy with the segmentation, you can move on to the Editing WM Volume step.

=== Option #3 (Niranjini's Method): ===
==== Segment with Matlab ====
Niranjini  created a matlab script that allows you to enter a range of intensities  that you would like to call wm. The script is located here:

{{{
/autofs/space/rock_004/users/hires/scripts/seg.m
}}}
And does this:

{{{
[v,M,mr] = load_mgh('../mri/T1.mgz') ;
i = find(v < 125 & v > 100) ;
vnew = zeros(size(v)) ;
vnew(i) = v(i) ;
save_mgh(vnew, '../mri/wm_init.mgz', M, mr) ;
exit
}}}
This  script loads the T1.mgz and finds intensities that are most likely  white matter, in this case - that which is between 100 and 125. The  script takes any values outside this and creates a new matrix where  these values are now set to zero so the wm intensites are all that is  left and this is saved as wm.mgz. If you do not have a T1.mgz (created  from the normalization step described below with the preprocess.csh  script) give the orig.mgz as your input or you can create a T1 with the  preprocess.csh script (just remove "-fonly control.dat" from the  script). Before running the script, hover over wm and gm voxels in your  input volume to find out what value most wm voxels are and what value  most gm voxels are then adjust the threshold numbers in the script  accordingly (with the max value wm reaches always on the left side).  Niranjni has several other versions of this script in  /autofs/homes/010/jini/scripts which may also be useful.

To run do:

{{{
matlab < seg.m
}}}
View  the wm_init.mgz over the orig.mgz to see if you are satisfied with the  segmentation. You may need to change the intensity range you gave the  script several times to find the best combination. If you still do not  feel you are getting a good segmentation, try out some of the optional  tips for improving it described below in the '''Optional''' section. Once happy with the segmentation, you can move on to the Editing WM Volume step.

=== Option #4 (Koen's Old Method): ===
This  is Koen's original tools to segment wm. This is here mostly for  historical purposes and probably does not need to be used over any of  the other methods. Koen's method is based on this script:

{{{
/homes/13/koen/EMtrialHIRES/ems_segment_hires.m
}}}
You  have chosen an orig volume with the best wm/gm contrast. You also need  to choose a volume with good CSF contrast (where CSF and other  background is the darkest) as a mask volume. Koen's script will segment  the orig volume after using a mask of white and gray matter obtained by  intensity thresholding the mask volume. In other words, the darkest  voxels in the mask volume will be removed from the orig volume leaving  just the gray matter and white matter. Whatever you choose as your mask  volume needs to be oriented and conformed to a 256x256x256 matrix. In  the parameter maps dir, if you were using flash30.mgz as the mask you  would do:

{{{
cp flash30.mgz ../flash30.mgz
mri_copy_params flash30.mgz orig_ras_noconf.mgz flash30_ras.mgz
mri_convert -c  flash30_ras.mgz  flash30_ras_conf.mgz
rm flash30_ras.mgz
mv flash30_ras_conf.mgz flash30.mgz
}}}
Run the segmentation script by typing 'matlab -nodesktop' in your terminal window. Then do:

{{{
addpath /autofs/space/rock_004/users/hires/scripts
addpath /path/to/subjid_hemi_recon/mri/
ems_segment_hires('/path/to/subjid_hemi_recon/mri/orig.mgz', 0.9, '/path/to/subjid_hemi_recon/mri/flash30.mgz')
}}}
The  first input volume should be the volume with the best gray/white matter  boundary, usually PD.mgz. The second input volume should be the mask  volume with the best CSF contrast. The number in between the two paths  in the command is the mask threshold and can range from 0-1 (0.7 is the  default) and can be changed to get the best segmentation. The higher the  number the more light voxels you will take away. You can always type  'ems_segment_hires' to get the help output.

In the parameter_maps directory, the white matter classification generated by the script is:

{{{
classification1.mgz
}}}
The gray matter classification is:

{{{
classification2.mgz
}}}
Make a copy of the white matter to put in the mri dir:

{{{
cp classification1.mgz ../wm.mgz
}}}
Then you will need to reorient the wm.mgz and conform it to a 256x256x256 matrix:

{{{
mri_copy_params wm.mgz orig_ras_noconf.mgz wm_ras.mgz
mri_convert -c  wm_ras.mgz  wm_ras_conf.mgz
rm wm_ras.mgz
cp wm_ras_conf.mgz wm_init.mgz
}}}
You can now move on to the Editing WM Volume step.

= Links =
FreeSurfer, ExVivo

= Author/s =
AllisonStevens
