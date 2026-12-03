#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Exvivo-Diffusion.aspx
----
<<BR>>
<<BR>>


'''Index''' <<TableOfContents>>

= Processing Ex vivo Diffusion Data =
= Miscellaneous =
To see info in diffusion dicom header, run dcm2nii on dicom.

= Lilla's Instructions =
== Overview ==
This section describes the most current way to process diffusion data collected on bay 3. The script has many of the same steps as Benner's but you only have to run a few commands.

== Unpacking and converting ==

Transfer your dicoms to a location you created using rsync as usual (for more instruction, see the [[TraumaProject]] wiki). Then copy the following script to your dicom directory and edit, replacing <dicom_file_name> with the file name from scan.log and changing the output file name convention and location, as needed. ***Run this script on launchpad***.
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/convert_diff_dicoms_bay3.csh
}}}

== Process diffusion data ==

The main script for processing ex vivo diffusion data (bay 3) is {{{process_exvivo_diff_data_bay3.sh}}}. This script is checked into !FreeSurfer dev.  To run it, type the following:
{{{
process_exvivo_diff_data_bay3.sh /path/to/case/configuration/file
}}}

You will need to copy and edit a configuration file for each case. You should store this file in your case's scripts directory. The configuration file is located here:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/exvivo_diff_config.sh
}}}

When editing the configuration file, you should put a 1 next to the processing steps you would like to run.  You should run 3 at a time in case of a crash, and should always check that all necessary files were created after each step. For a list of outputs after each step, see the README file here:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/scripts/process_exvivo_diff_README
}}}

You will need to run the last couple of steps (doprebed, dobed, and dopostbed) all on a powerful machine. Right now you should run them on oribi, as implementing the correct resources on launchpad to run bedpostX is still in the works. Doprebed only sets up the necessary structure to run dobed (bedpostX). To run dobed you will need to run a command that will be output as text in terminal from the doprebed step. If you can't find the correct command you can find it by using tail /path/to/log.txt. The last step, doprobtrk, requires ROIs so only run that if you know those ROIs have already been created (perhaps by Brian or one of his techs, or whoever you are collecting the data for). 

As for the other parts of the configuration file:
 * dcmdir = path to dcm directory
 * dcmlist = index number(s) for diffusion scans (found in the scan_log.txt after unpacking dcms)
 * bvecfile = This is a table of bvecs for the gradient number you chose.
 The files will be located here:
 {{{
 /autofs/space/andromeda_003/users/benner/diffgrad
 }}}
 Where gradient_mgh_dti80.gdt is the bvecs file for a scan that had 80 diffusion weighted gradients. You will need to add the appropriate number of rows/columns of zeros depending on the number of low b scans that were run. 
 * bvalfile = This is a list of bvalues, one for each gradient direction. Low b gradients will have a value of 0. The rest of the gradients will take the number of the effective b value, which you will need to calculate using the method [[ExvivoDiffusion#Calculatingeffectiveb-value| below]]. If you have a scan of 10 low b and 80 diffusion weighted gradients, your file will have 10 zeros and 80 repetitions of the effective b value. There should be one number per line.  
 * dwidir = path to generated output directory
 * lobmaskthresh = BET threshold (usually kept the same)


= Benner's Instructions =
== Introduction/Overview ==
Use Ruopeng's tool, Trackvis. Instructions are [[http://www.trackvis.org/dtk/?subsect=introduction|here]].

And you would also need to enter the b0 volumes (in the GUI), which is the difference between the number of volumes and the number of diffusion directions. It's also in the DICOM header with this tag: sWiPMemBlock.alFree[8]

General info: Gradient directions can be found at:

 * up to 99 at: http://www.nmr.mgh.harvard.edu/~benner/Siemens/N4/DTI/diffgrad/
 * 100 to 300 at: http://www.nmr.mgh.harvard.edu/~benner/Siemens/N4/DTI/diffgrad/other/

(use .gdt file to paste into dtk and save it with mgh_dti_## name where ## is number of directions - most gradient files are already properly stored in the correct directory)

Relevant scripts are located:

{{{
/autofs/space/rock_004/users/hires/scripts/benner_diffusion_scripts
}}}
Can run the scripts using full path.  Copy these scripts to the scripts dir of the case that you are processing, as the files may need to be edited to fit the scan you ran.

## To be able to run the scripts: From your home directory
## {{{
## If directory does not already exist: mkdir public_html
## cp -p /autofs/cluster/exvivo/rock/4/users/hires/scripts/benner_diffusion_scripts ~/bin (this finds the correct gradient table)
## ln -s /space/public_html/benner/siemens  ~/space/public_html/USERNAME
## cp /autofs/cluster/exvivo/rock/4/users/hires/scripts/benner_diffusion_scripts/count_tb.pl  ~/bin
## }}}
## ''' Note: Consider running all of these scripts on your machine and moving data to the cluster later. The coregistration step is especially slow and may run slower on the cluster. '''
'''NOTE: '''In October 2016, the file names for the original diffusion weighted data and processing script were changed from dti.nii, dti_fixed.nii and fix_exvivo_dti_drift.m to dwi.nii, fwi_fixed.nii and fix_exvivo_dwi_drift.m. The names implied this was diffusion tensor images, but it was not, just the original DWIs.

Overview:

 * Unpacking and converting
 * Check and fix temperature changes (script: fix_exvivo_dti_drift.m - to correct any signal intensity drifts due to heating, etc.)
 * Reconstruct diffusion data and tracts --use dtk, run_dtk script currently has issues, and is only a wrapper for the dtk GUI

## (script: run_dtk - a wrapper around Ruopeng's DKT scripts)
 * Coregistration (script: coreg_exvivo2 - co-registering the data in case of: shift over the duration of one scan or excessive eddy current distortions or to co-register multiple scans). '''Currently not working, and haven't been used for initial bay 3 DW-SSFP scans (November 2015). May be worth investigating for the future'''

== Unpacking and Converting ==
## Make diff directory and subdirectories for each run:
##
## {{{
## mkdir -p diff/run1
## mkdir -p diff/run2
## }}}
Make a diff directory where you will convert your dicoms. unpack data: *check scan.log to find dicom series associated with diffusion runs, then convert those to nifti. For example, with the current protocol we would run this (these can be run on launchpad as well using pbsubmit):

{{{
mkdir diff
cd dicom
mri_convert dicom_file_1 ../diff/b0s.nii
mri_convert dicom_file_2 ../diff/dwi_dirs1-30.nii
mri_convert dicom_file_3 ../diff/dwi_dirs31-60.nii
mri_convert dicom_file_4 ../diff/dwi_dirs61-90.nii
}}}
## {{{
## cd dicom
## mri_convert dcm ../diff/run1/dti.nii
## mri_convert dcm ../diff/run2/dti.nii
fslmerge or mri_concat can concatenate nii files that have diffusion directions split up between several different series. Change into the diff directory created in the previous step, and run this:

{{{
mri_concat --i b0s.nii --i dwi_dirs1-30.nii --i dwi_dirs31-60.nii --i dwi_dirs61-90.nii  --o dwi.nii
}}}
## }}}
Open volumes:

{{{
freeview diff/dwi.nii
}}}
## {{{
## cd ../diff/run1
## fslview dti.nii
## }}}
Scroll through all of the volumes looking for artifacts and making sure there are the correct # of directions and b0s.

Then check the orientation of the brain and make sure that it is correct, i.e. axial view in Freeview is actually axial, sagital is sagital and so on.  Also check the left-right orientation of the hemi and make sure it matches up with what the brain is listed as in case_status.

== Check and Fix Temperature Changes ==
## copy relevant matlab scripts to diff directory so you can play around with threshold parameters if need be.
## {{{
## cp scripts/*.m diff
## matlab.new fix_exvivo_dti_drift.m
## }}}
Open the {{{fix_exvivo_dti_drift.m}}} that you copied to the case's scripts directory, and make sure parameters and file locations are correct. The variables {{{nB0}}} and {{{mri}}} should be set to the number of b0s in your scan, and the full path to the concatenated dwi.nii file ('''NOTE: b0s must be the first frames in this scan''').  These variables are in lines 45 and 49, respectively.  Other than that, the rest of the file shouldn't need to be changed.  Run the command as follows:

{{{
cd scripts
matlab.new < fix_exvivo_dwi_drift.m
}}}
Output will be several PNG files and dwi_fixed.nii in the scripts dir. If figures popup, do not close them until the script finishes.

Figure 1 shows B0.  Figure 2 shows DWI.   Figure 3 shows the mask that was automatically created.   Figure 5 shows the change in signal over time (really number of measurements) which is likely due to the temperature change - it all shows what the signal will be if this is fixed. Figure 6 shows a zoom in on the fixed signal intensities Figure 7: shows ?  All figures are automatically saved as .png files

When MATLAB is done running, make sure the threshold values it used to create mask did a good job:

{{{
gthumb mean_b0.png mean_dwi.png dwi_mask_bgthres_b0_0100_2000_dwi_0200_4095.png
}}}
The last image should look like brain with bag and plp removed.  The other two images can help you see what is bag and plp.  If mask is no good, go into matlab script,  change thresholds and re-run it.  Once you are satisfied with these thresholds, record them for later (min and max for DWI and b0).

Take a look at the graph:

{{{
SI_mean_fit_exp.png
}}}
The graph illustrates change in signal intensity over time due to the brain's change in temperature over time.  Compare meanVals to meanValsFixed to see how much of a change in signal intensity there is if we go with the fixed version (which seems to set it at the lowest intensity).  The big drops in the beginning can be ignored as they relate to the B0's.  Check the graphs after temperature correction for unexpected results. (Note: we should add in a screenshot of typical graphs) Also take a look at the volume that was fixed for this change in temperature and compare it to the original volume:

{{{
freeview dwi_fixed.nii ../diff/dwi.nii
}}}
## If you do not see much of a change in either the graph or the volumes, then is it probably not necessary to use the fixed volume.  Move dti_fixed.nii, the png files created, the matlab scripts, and fix_exvivo_dti_drift.txt to a new dir called exvivo_drift_tests.
## If there is a huge change, move dti_fixed.nii to the diff dir and as your input into dtk instead of dti.nii (we are looking for better SNR in the fixed volume).
## ''' NOTE: even though the change may be minor, it seems that better tracts are created with dti_fixed.nii.  It is probably better to use this version in dtk, or run both versions and compare them.'''
Changes might not be apparent by just looking at the dwi_fixed.nii and dwi.nii, so it is best to run both versions through dtk and compare the tracts afterwards (see below for instructions).

== Reconstruct Diffusion Data and Tracts ==
Process with Diffusion Toolkit (DTK) defaults to choose threshold values for mask.  This is a GUI wrapper to various deterministic tractography programs, and can be opened by running {{{dtk}}} from the command line.

## Move or copy diffusion dicom to each corresponding run dir (this allows it to find gradient table in header):
## {{{
## mkdir dicom
## cp ../../dicom/dcmseries dicom/
## dtk64& (dtk64 is the same as dtk found here: ~rpwang/bin/dtk)
## Enter path to dti.nii
## }}}
First process using the DTI Imaging model. Under "Reconstruction", for raw data file, choose either the dwi.nii file or dwi_fixed.nii file.

Calculate the effective b-value (see above), and input that as Maximum b value (for TBI diffusion scans, this value is 4080). Select Gradient Table based on number of gradient directions. (If you  need to add a gradient table find them in Benner's directory and copy  and paste information - formatting is important). You can confirm that  the gradient table is the same as the ones on Benner's website, above.   For bay 3 scans, the gradient tables will have a prefix "mgh_dti_"  followed by the number of directions chosen on the scanner.

Make sure number of B0 volumes is correct.  To check this:

{{{
Can scroll through the frames of the volume in freeview until there are no longer any B0 volumes left and the number of b0 volumes is 1 + the frame number

OR

use:
mri_probedicom --i 564000-000025-000001.dcm | grep sWiPMemBlock.alFree
The number of b0 volumes is the value corresponding to sWiPMemBlock.alFree[8]
}}}
Choose output prefix (dti_dtk is best or dti_dtk_fixed if using the fixed volume) with full path to where data is saved. For example:

{{{
/autofs/cluster/exvivo2/edlow/LETBI/LETBI_001/diff/dti_dtk
}}}
Under "Tracking", use the Auto check box for Mask  threshold. The preferred angular threshold for the TBI project is 60, but this can  be altered depending on the project. Select Run.

After DTI processing is done, run HARDI/Q-Ball processing.  Change the output_prefix to something like {{{/full/path/to/diff/qbi_dtk}}}.  The rest of the parameters should be the same as dti processing.

=== Inspection of results ===
When dtk processing it is done running, load the first eigenvector and the fa map to check the tensors and make sure that everything looks correct:

{{{
freeview --dti dti_dtk_v1.nii dti_dtk_fa.nii
}}}
 * No holes in the fa map (masking problems), no unusual values/intensities/noise
 * Good contrast between gm and wm
 * Smooth
 * Colors look okay and there is no greening problem or bias in color that is not anatomical (for examples, see [[http://www.nmr.mgh.harvard.edu/~almoreau/tbi/tbi_diffusion|here]]. EXC008 and EXC010 have very bad green bias.)
 * Check tensors (need advice on how to do this)

Then inspect tracts for the dwi_fixed.nii and dwi.nii in {{{trackvis}}}.

{{{
trackvis dti_dtk.trk
}}}
You can look at the fixed vs. unfixed and compare them to see if there are more or less tracts. If you want to open both tracts at once (make sure your computer can handle it!), make sure to use the --new_instance flag in trackvis.

Turn off filters and look at whole brain/hemi. Compare the two versions and pick which one you will move forward with for creating ROIs/tract groups. When you have done this, continue with the steps below.

##First locate the CST and place a sphere ROI in the internal capsule. Make sure to turn off skip and slice filters when you have created your CST tract.
##For the CC, load the FA color map in trackvis, and move through the slices in the anatomical sagittal view. Look for the slice where the corpus callosum region is mostly a uniform color, and make a hand drawn ROI covering it.
##Diagrams to help with localization of these tracts can be found here:
##{{{
##/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/tract_diagrams
##}}}
##Then, choose and X filter (one that goes through the midline via the sagital plane) and turn off skip. This will give you a nice overall picture of many major pathways in the brain.
##Save your scene and ROIs before exiting.
=== Creating Tracts ===
A first step to see if the results look reasonable is to draw some ROIs to create major tracts. These instructions will show you how to isolate the major white matter pathways and will allow us to create a standardized  QA system for diffusion data.

The scene file used for the examples below can be found here:

{{{
/autofs/cluster/exvivo2/C2_Bay3_20160415/diff/dti_fixed/scenes/ani_scenes/dti_dtk_scene_aniv_05032016.scene
}}}
A useful paper that many of these ROIs are based off of can be found here: [[attachment:Terrier-MS-thesis-Tractography-French.pdf]]

Open your data in trackvis. You can load the DTI data or the QBI data. DTI data usually looks cleaner  and might be easier for isolating tracts.

{{{
trackvis dti_dtk.trk
}}}
Take a look at the overall tracts (should be named something like "Track 1" in Trackvis). To do this, turn off any x, y, or z filters that might be on. When you uncheck the boxes, they will appear grayed out.

{{attachment:turn_off_filters.png||width="1500"}}

You should then see the brain looking more full.

{{attachment:track1_filters_off.png||width="1500"}}

If you lower the skip you can see even more tracts and you can check to see if you notice cortical folding patterns. A good percentage to see this is ~75%. '''DO NOT TURN SKIP OFF COMPLETELY.''' The data is too large for most computers to handle, so normally with the track1 data we need to skip showing most of the data so that we can work with it in a reasonable size. If you turn off skip completely for track1, Trackvis might freeze or crash. Skip determines the number of tracks to display based on a random number generator which decides whether to show the next track or not. This causes the skipping to be even across the tracks to reduce bias when representing the whole picture. After you check the brain, you can put skip back up to what it was originally (usually ~98% or so).

{{attachment:skip_75.png||width="1500"}}

Then, right click on Track1 and select "Hide".

{{attachment:hide_track1.png||width="1500"}}

You are now ready to begin isolating specific white matter pathways in the brain!

----
=== Corpus Callosum (CC) ===
{{attachment:CC_tract.png||width="500"}} {{attachment:CC_tract2_cropped.png||width="500"}} {{attachment:CC_tract_withFA.png||width="500"}}

The corpus callosum is one of the easiest tracts to check. Start by loading the FA or FA color map into trackvis (if you haven't already done so).

Then locate the viewing pane with the sagital view of the brain. Find a slice where the corpus callosum stands out as mostly one color. For whole brains, this is usually in the center spot between the two hemispheres. Then, initiate a new, hand drawn ROI and rename it "CC1".

==== ROI1: CC1 (yellow) ====
 * '''Type:''' hand draw
 * '''Plane:''' sagital
 * '''Operator''': Inclusion (AND)

{{attachment:CC1.png||width="1500"}}

Right click on the CC1 ROI under the "ROIs" section and select "create new tract group."

You should now see the corpus callosum as Track2. Rename the track to "CC" and inspect the bundle for fullness and continuity.

You will likely see a lot more than just the CC present in this tract bundle. If you really want to isolate the CC only, you will need to add two additional ROIs inferior to the CC and set them as "NOT" to exclude anything passing through them. It's easiest to draw a rectangle ROI in the axial view for these ROIs. You can name them CC2 and CC3.

==== ROI2: CC2 (green) (optional) ====
 * '''Type:''' hand draw
 * '''Plane:''' axial
 * '''Operator''': Exclusion (NOT)

{{attachment:CC2.png||width="1500"}}

==== ROI3: CC3 (orange) (optional) ====
 * '''Type:''' hand draw
 * '''Plane:''' axial
 * '''Operator''': Exclusion (NOT)

{{attachment:CC3.png||width="1500"}}

You might need to play around with the Inferior-Superior position of these ROIs depending on how the brain is warped or tilted and which fibers are still present.

==== Length Threshold ====
 * '''Low:''' 0mm
 * '''High:''' 150mm

----
=== Cortical Spinal Tract (CST) ===
{{attachment:CST_tract1_cropped.png||width="500"}} {{attachment:CST_tract_withFA1_cropped.png||width="500"}} {{attachment:CST_tract_withFA2_cropped.png||width="500"}}

==== ROI1: CST1_rh (yellow) ====
 * '''Type:''' hand draw
 * '''Plane:''' axial
 * '''Operator''': Inclusion (AND)

Click on the splenium of the corpus callosum in the sagittal window. This will bring you to an axial slice where you will be able to see a rather large block of CST fibers. They should be blue if the DTI is oriented correctly, but might be other colors since we do not put the brain in true head-first supine position. In this case, they appear green in the color FA.

Use a hand drawn ROI to isolate this block of fibers, being careful not to include surrounding tracts (in this case, the blue tracts that are running next to either end).

{{attachment:CST1_rh.png||width="1500"}}

==== ROI2: CST2_rh (orange) ====
 * '''Type:''' hand draw
 * '''Plane:''' axial
 * '''Operator''': Inclusion (AND)

Find an axial slice that goes through the brainstem and shows the cerebral peduncles as two distinct bulbs. Use a hand drawn ROI to isolate the right peduncle.

{{attachment:CST2_rh.png||width="1500"}}

==== ROI3: CST3 (blue) ====
 * '''Type:''' hand draw
 * '''Plane:''' sagittal
 * '''Operator''': Exclusion (NOT)

This ROI can be used for both the lh and rh, so we have just called it CST3. This ROI will be used to isolate only the right hemisphere tracts and exclude everything else from the other hemisphere. Locate the sagittal slice between the two hemispheres and add a square ROI in the sagittal plane. Do not extend it all the way down to cover the brainstem, as the fibers here mingle from the lh and rh and we do not want to lose anything.

{{attachment:CST3.png||width="1500"}}

==== ROI4: CST4 (pink) ====
 * '''Type:''' hand draw
 * '''Plane:''' coronal
 * '''Operator''': Exclusion (NOT)

This ROI will be used to isolate any fibers running anterior-posterior that are not in the CST. Draw an ROI covering the cerebellum, directly behind the brainstem. You might need to leave a small hole for the brainstem to come through, since with ex-vivo the brainstem can be warped or curved and appear in slices that are more posterior than what is seen in-vivo.

{{attachment:CST4.png||width="1500"}}

==== Length Threshold ====
 * '''Low:''' 0mm
 * '''High:''' 150mm

Repeat this same procedure for the other hemisphere, making sure to label the tract and ROIs with a "_lh" suffix.

----
=== Inferior Longitudinal Fasciculus (ILF) and Inferior Fronto-Occipital Fasciculus (IFOF) ===
{{attachment:ILF_IFOF_tract_cropped.png||width="500"}} {{attachment:ILF_IFOF_withFA1_cropped.png||width="500"}} {{attachment:ILF_IFOF_tract_withFA2_cropped.png||width="500"}}

The ILF and IFOF run anterior-posterior through the brain. These tracts are usually treated as separate bundles, but since we just want to get an overall look at the tracts, we can use more general ROIs to group both together. You can use the FA map or the adc file to better see the anatomical landmarks for these ROIs.

==== ROI1: ILF_IFOF1_rh (red) ====
 * '''Type:''' hand draw
 * '''Plane:''' coronal
 * '''Operator''': Inclusion (AND)

This ROI starts at the beginning of the ILF and part way through the IFOF. Draw an ROI in coronal view that covers the right hemisphere temporal lobe.Exclude the hippocampus, as this area often contains fibers that go to other pathways.

{{attachment:ILF_IFOF1_rh.png||width="1500"}}

==== ROI2: ILF_IFOF2_rh (pink) ====
 * '''Type:''' hand draw
 * '''Plane:''' coronal
 * '''Operator''': Inclusion (AND)

Draw another ROI at the posterior end of the brain, covering the ventricle and surrounding cortex. Different brains may have fibers that are slightly different lengths. If you are having trouble isolating this tract group, try shifting the ROIs along the anterior-posterior axis to make them closer together or further apart. You can also try looking at each ROI separately to see what fibers pass through it and if they are reaching your second ROI.

{{attachment:ILF_IFOF2_rh.png||width="1500"}}

==== Length Threshold ====
 * '''Low:''' 0mm
 * '''High:''' 120mm-150mm

Repeat this process for the other hemisphere, making sure to label the tract and ROIs with a "_lh" suffix.

Save your scene and ROIs before exiting.

----
== Coregistration - work in progress ==
Coregister low-b volumes for first run:

{{{
/autofs/space/rock_004/users/hires/scripts/benner_diffusion_scripts/coreg_exvivo2 -b 8 -d dti -o 12
}}}
Where -b sets number of lowb volumes  (see above for how to figure this out)  -d is the prefix of the files you are running this on (use dwi_fixed if running on the fixed volume) - o sets the degrees of freedom (DOF)

Benner suggested running with both 6 DOF and 12 DOF and comparing.  Sometimes 12 DOF can fix the eddy current distortions (claims that eddy_correct messes up things with exvivo so do not use that binary)

This step will need to be done twice for other runs in order to register it to the first run.  The process is to coregister the lowb volumes within a run and then coregister across runs.  When doing that, create a dir above the run directories called 'mean' for the co-registered runs.  Be sure the thresholds specified in run_dtk are the same across all runs of the registration will not work well.

To register across runs:

{{{
cd run2 (process data there)
/autofs/space/rock_004/users/hires/scripts/benner_diffusion_scripts/coreg_exvivo2 -b 8 -r ../run1
}}}
-r should be used to register the other runs to the first run processed

(not sure how it will get into dir 'mean' there is no way to specify it seems?)

== Notes from Allison about masks - work in progress ==
Here are some notes from Allison to check thresholds and alter the mask used for dtk processing.  As of Nov 2015, the run_dtk script wasn't working due to outdated paths, and may need to be corrected to alter the mask threshold in this way. Thresholds can also be input in the dtk GUI if the Auto box is unchecked.

{{{
fslview dti_dtk_b0.nii dti_dtk_dwi.nii
}}}
With b0 visible, click in dark sections to see intensity value.  Enter this value as min and max and hit enter.  Does this get rid of bag and plp without taking away brain? Find min and max value that does for the b0 and dwi volumes and write these numbers down for later.

Now that we know what to use as a threshold, we will re-run dtk with this information (using script run_dtk):

{{{
/autofs/space/rock_004/users/hires/scripts/benner_diffusion_scripts/run_dtk -d dwi.nii -m dwi 120 4095 -n bo 200 2000
}}}
Note:  -d specifies the name of the input volume.  IF you were using the fixed volume, specify: -d dwi_fixed.nii -m specifies one mask (dwi) and the min and max for it and -n specifies the second mask (b0) and the min and max for that.

Another option might be to run:

{{{
/autofs/space/rock_004/users/hires/scripts/benner_diffusion_scripts/run_dtk -b 157 -d dwi.nii
}}}
where -b is the b0 threshold value that was the darkest in the b0 volume (??? not sure what this flag does)

The mask can be edited manually if need be (more to come about masks).

= Jennifer's instructions =
For pre-processing of the ex vivo Connectome diffusion data, off the top of my head I guess the key steps are to:

a) check the data carefully for artifacts and throw out any volumes that are corrupted beyond repair (hopefully none but I had some unexplained problems with some of my initial acquisitions)<<BR>> b) correct for eddy currents (I would use the FSL tools), you won't have opposite polarity gradients nor blip up/blip down but as long as you have sampled diffusion directions on the whole sphere and not just half, then FSL's new "eddy" tool for eddy correction **should** do a reasonable job. Be careful to identify the correct axis as the phase-encoding axis though, it will likely be a different axis compared to in vivo. You may want to calculate the eddy current correction on an under-sampled version of the data to save time. <<BR>> c) correct for field drift using FLIRT constrained to shifts along the phase-encoding axis.<<BR>> d) concatenate the matrices for b) and c) and apply them in a single step to avoid unnecessary blurring<<BR>>

After that it, it's just a matter of getting the data and the bvecs and b-val files in the right order/format for whatever type of software you wish to use for voxel-wise estimates and tractography analyses.

In general the eddy currents should be less severe compared to in vivo data because the read-out is segmented and therefore much shorter but I did still see evidence of eddy currents in the ex vivo data I acquired.

== Calculating effective b-value ==
To calculate effective b-value of SSFP scans, the MATLAB function S_DWSSFP is used.  This is found here:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/S_DWSSFP.m
}}}
The formula is:

{{{
diffusion_weighted = S_DWSSFP(Gmax, Gdelta, flip, TR, T1, T2, ADC)
low_b              = S_DWSSFP(Gmax,      0, flip, TR, T1, T2, ADC)
b_eff = (-1/ADC) * log (diffusion_weighted/low_b)
}}}
T1, T2, and ADC are Jennifer !McNab's best estimate for ex vivo wm, so these values will not change between scans, while Gmax, Gdelta, TR and flip could change depending on the scan protocol. A suggested effective b-value is between 3000 and 4500.

For a real example, a 750um diffusion sequence could have the following parameters:

{{{
Gmax (gradient amplitude) = Noise level x PRESTO Gradient Moment factor (should be 40 or less, not what it says in protocol) = .80 x 40 mT/m = 32 mT/m = 3.2 G/cm
Gdelta (gradient duration or bvalue) = 20,000us = 20ms = .02s
TR = 30.19ms = .0319s
flip = 60 deg
T1 = 400ms = .4s
T2 = 45ms = .045s
ADC = 8e-5 mm^2/s
}}}
Substituting these values into the equation, the following line can be ran in MATLAB:

{{{
(-1/(8e-5))*log(S_DWSSFP(3.2,.02,60,.03019,.4,.045,8e-5)./S_DWSSFP(3.2,0,60,.03019,.4,.045,8e-5))
}}}
The following file contains some more notes related to this calculation:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/effective_bval_notes
}}}
