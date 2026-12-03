#acl ExvivoGroup:read,write,delete,revert All:
This page is to document the scanning for Andre's hippocampus R21 project.
<<BR>>


== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Andre-HP.aspx
----
<<BR>>
<<BR>>



<<TableOfContents>>

----
= Protocol Location (on Scanner) =
{{{
Investigators--> Andre --> Hippocampus_100um_wdiffusion
##previous:hippo_100um
}}}
Make sure that all sequences on this protocol are autoscaled before running! If necessary, pull sequences from a recent case scanned instead.

Scan under "pmb" for now, we are still working to straighten out a scanner account for this grant.

----
= Other Documentation =
 * Detailed information about individual scan sessions and data information can be found in brains_scanned (google sheets)
 * Information about cases scanned and labeling progess can be found in case_status (google sheets)
 * Detailed information about labeling progress (specific slice numbers, criteria etc. ), SNR/CNR tables and other calculations can be found on Hp Labeling (google sheets). Contact Emma Boyd or Andre if you need access to this sheet.

----
= Scanning Notes =
 * The FOV might seem larger than necessary, but '''do not change it, even if it will wrap'''. We want all samples to have identical SNR.
  * '''Do not rotate the FOV''' unless necessary!
 * '''Localizer: '''
  * Make sure PA2 coil is checked (or whatever you are plugged into in the 8 channel) and '''not "vol"'''
  * All scans should be PA2 (or whatever channel you are using)
 * '''Shimming:'''
  * check before the first scan that the scanner is using the appropriate TRX
  * It should be ~5-8V, '''not 100!''' the solenoid cannot handle that high voltage.
  * If it is 100V, change it to 5V and run adjustments.
  * You can also try checking the plug in the back of the 8ch receive coil. The plug for the 30mm solenoid should automatically put the voltage in the correct range
 * '''Main scan ( FAs 15 25 35, at least 4 runs of each): '''<<BR>>
  * Check the FFT factor after the first scan by measuring the min/max values
  * Go to the brightest slice and use the circle measure tool to get your min/max values
  * The samples normally average around 500 for a max, but 500-2000 is acceptabl. If it is ~400-500 it is best to leave it alone
   * For I41_hp_smallsol_100um, we changed the FFT from 3 to 9 becuase the values were ~200-300
  * If you do need to change the FFT make sure you can still fit in the whole scan. It is better to have slightly lower values and a little extra noise than to not have a complete set of flash scans
  * The default FFT value for main scans is 3
 * '''TSEs (around ~6hours total): '''
  * For Tse scans, the total scan time is what matters. Andre suggested   scanning for a total of ~ 6 hours. So if the FOV box changes size ('''which  it shouldn't,''' but just an example) and the scans were shorter, you  would run enough to total 6 hours. <<BR>>
 * '''Trufi Diffusion:'''
  * check with Andre first before running any diffusion sequences. He may still be testing them.

'''If you have extra time, let Andre know because he might want to run some of his own tests'''.

----
= Scan Protocol =
****all scans should have 'autoscale' checked****
****all scans should ONLY have 'PA2' coil checked****

== QA scans: ==
Localizer_PA2_64mm = 8.1s

gre_mgh_localizer_400um = 2:46

'''Total QA: ~ 2:55'''

== Flash scans (repeat 4 times): ==
flash_100um_15deg = 1:01:29

flash_100um_25deg = 1:01:29

flash_100um_35deg = 1:01:29

'''subtotal = 3:04:27 '''

'''total for 4 cycles = 12:17:48'''

== Tse scans ==
tse_hi_TE78ms_TF9_100um =  3:50:26

tse_hi_TE78ms_TF9_100um =  3:50:26

'''Total Tse: 7:40:52 '''

== Trufi ==
trufi_mgh_hires_100um_0deg = 52:39

trufi_mgh_hires_100um_180deg = 52:39

trufi_mgh_hires_100um_90deg = 52:39

trufi_mgh_hires_100um_270deg = 52:39

trufi_mgh_hires_100um_45deg = 52:39

trufi_mgh_hires_100um_225deg = 52:39

trufi_mgh_hires_100um_135deg = 52:39

trufi_mgh_hires_100um_315deg = 52:39

'''Total Trufi''': '''7:01:12 '''

== Trufi Diffusion ==
trufi_diff_tb_nonsel_200um_10000ms_18dir = 4:31:48

'''Total Trufi Diffusion''': '''4:31:48'''

== Total Scan Time: 31:34:35 ==

----
= Log the Scan =
 * Please log details of the scan under the small solenoid data collection form (martinos.org/~lcngroup) (google forms)

 * Please log the scan in the '''case_status  '''google doc under the tab for Andre's hp project. Update it as you go along.

 * Please log the scan in the  '''brains_scanned''' google doc. Update it as you go along.

 * Create a section for each case on the '''HP Labeling''' google sheet (only if you are labeling, otherwise Emma will create this).

----
= Data Processing =
== Data Location ==
Data for this project is being stored here:

{{{
/autofs/space/vault_007/users/andre_hp/
}}}

##{{{
##/autofs/cluster/gerenuk/user/andre_hp/
##}}}
Please create a new case folder in this location, if you have not done so already. See naming convention below.

== Naming Convention ==
{{{
CASENAME_ROI_smallsol_100um
}}}
'''Examples:'''

 * I37_hp_smallsol_100um
 * I37_posterior_hp_smallsol_100um
 * I25_hp_bl4_smallsol_100um

If a case is a rescan, put the date on the end in MMDDYY format

##Not linking at the moment
== Link to hires ==
 All scans should be linked the the case's main directory in hires (/cluster/exvivo/rock/4/users/hires)

{{{
cd /autofs/space/vault_006/exvivo/rock/4/users/hires/<casename>
ln -s /autofs/space/vault_007/users/andre_hp/<casename> .
}}}
== Transfer Data from Bourget ==
Use findsession to locate the dicoms on Bourget and copy them to the case directory you just made.

{{{
findsession <name you used to register subject on scanner>

cd /autofs/space/vault_007/users/andre_hp/<casename>

rsync -a <directory on findsession> .
}}}
Change the group permissions to 'recon' using the setgrp command. This will make sure all directories, subdirectories, and files are changed, and that the correct permissions are set.

{{{
setgrp recon /autofs/space/vault_007/users/andre_hp/<casename>
}}}
Rename the transferred directory to 'dicom'.  For example:

{{{
mv TrioTim-18001-20071025-182700-785000 dicom
}}}
== Make Other Subdirs ==
There are a few subdirectories you must make for processing. Here is what a typical case folder should look like:

{{{
<CASENAME_ROI_smallsol_100um>
       |
      dicom mri scripts snapshots NOTES protocol.pdf
             |
            flash trufi tse parameter_maps
}}}
Please create the subdirectories and files.

For an explanation of these directories, please see[[https://surfer.nmr.mgh.harvard.edu/fswiki/https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoDataCollection#IndividualScanFolder|here]]

== Unpack Dicoms ==
Login to '''launchpad''' or '''tensor''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd /autofs/space/vault_007/users/andre_hp/<casename>/dicom
pbsubmit -f -m <your username> -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
Your own machine can handle unpacking data just fine but will likely take much longer.

== Convert Dicoms to *.mgz Files ==
Exit launchpad.

Copy the convert_everything script and convert_trufidiff from the main scripts directory (or a previous case) to your case's dicom directory

{{{
cp /autofs/space/vault_007/users/andre_hp/scripts/convert_everything.csh /autofs/space/vault_007/users/andre_hp/<casename>/dicom
}}}
Now you can open your copy of the script and modify it or make changes as needed.  '''Make sure you are not on launchpad.'''

 * Change the username from 'aniv' to your username
 * Change the dicom names (MR.#) to the correct dicom names from your scan.log file
 * Add more runs/resolutions if necessary

Run the scripts from your dicom directory in launchpad.

{{{
./convert_everything.csh
./convert_trufidiff.csh
}}}
== Average the TSEs ==
Before averaging, you should go through all of the .mgz files in your tse directory and make notes about the quality and if there is motion  or other artifacts. Take snapshots of big problems.

Use mri_average to average the two tse scans on launchpad. '''Make sure to source freesurfer first.'''

{{{
pbsubmit -f -m <username> -c "mri_average -noconform tse_hi_TE78ms_TF9_100um_run?.mgz tse_hi_TE78ms_TF9_100um_avg.mgz"
}}}
== Concatenate Trufi Scans ==
Before concatenating, you should go through all of the .mgz files in your trufi directory and make notes about the quality and if there is motion  or other artifacts. Take snapshots of big problems.

Combine the runs using mri_concat.

{{{
mri_concat --i trufi_mgh_hires_100um_*deg.mgz --o trufi_mgh_hires_100um_concat.mgz
}}}
Compute the root mean square of the concatenated volume (--rms only allows one input).

{{{
mri_concat --i trufi_mgh_hires_100um_concat.mgz --rms --o trufi_mgh_hires_100um_concat_rms.mgz
}}}
== Average the MEF Runs ==
Before averaging, you should go through all of the .mgz files in your flash directory and make notes about the quality and if there is motion or other artifacts. Take snapshots of big problems.

Some questions you could answer:

 * Is there motion between odd and even echoes? (Usually there is a little, since they distort in different ways. But it should not be too terrible).
 * Is there motion between runs of the same flip angle? (Make note of which runs have motion, so that you know which runs to exclude from averaging)
 * Is there motion between different flip angles? (This could be important to note for creating the averages across all FAs)

We want to create an average of 3 runs for each flip angle. We collect 4 runs of each FA, so there is room to choose the best three runs and discard the worst.

This is where your observations come in handy! If you noticed there was motion between runs of the same FA, leave out the run that is the most different/shifted.

Make a note about which files are going into your averages, and which are not.

Copy this script to your case's flash directory:

{{{
/autofs/space/vault_007/users/andre_hp/scripts/avg_mef_runs_sol.csh
}}}
Change the script to the correct username for pbsubmit.

Run the script from your flash directory on launchpad. Call the script and give it arguments for the 3 best runs. So if your three best runs were 2 3 and 4 you would do:

{{{
./avg_mef_runs_sol.csh 2 3 4
}}}
 * When the averages have been created, go through and make notes about quality
 * Take snapshots of major problems

== Make Parameter Maps of Averaged Volumes ==
This step uses the averages to estimate T1, PD and T2star maps. Run the commands from the flash directory, and make sure output gets stored in mri/parameter_maps. '''Ssh to launchpad and make sure to source freesurfer first.'''

'''Note: '''To make the T2star map, all the echoes have to be called individually

{{{
cd flash
pbsubmit -f -m <username> -c "mri_ms_fitparms -cubic -n 0 mef??_100um_echo?_avg.mgz ../parameter_maps"
}}}
The output volumes should be:

{{{
flash15.lta  flash25.lta  flash35.lta  PD.mgz   T1.mgz
flash15.mgz  flash25.mgz  flash35.mgz  sse.mgz  T2star.mgz
}}}
Check the .mgz files in freeview and make notes on quality. Take snapshots of major problems.

== Reconstruct diffusion data and tracts ==
First, run dtk from the command line.

Under "Reconstruction", for raw data file, choose your converted .nii file (the name was specified in convert_trufidiff.csh).

Then, calculate the effective b-value for the scan using the method found [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoDiffusion#Calculatingeffectiveb-value| here]] and input that as the Maximum B value under 'Reconstruction'. 
'''Note: ''' 1) The naming convention for the trufi_diff scans is as follows: trufi_diff_tb_nonsel_resolution_gradientduration_#directions.nii So, for the scan trufi_diff_tb_nonsel_200um_10000ms_18dir, 10000ms is not the b-value but the gradient duration.
             2) You must find values for TR and flip angle in the scan protocol.


Select Gradient Table based on number of gradient directions. Use mgh_dti for now.
##Ask andre- are these only for bay 3 scans??

Make sure number of B0 volumes is correct.  To check this:

{{{
Can scroll through the frames of the volume in freeview until there are no longer any B0 volumes left and the number of b0 volumes is 1 + the frame number

OR

use:
mri_probedicom --i <dicom file> | grep sWiPMemBlock.alFree
The number of b0 volumes is the value corresponding to sWiPMemBlock.alFree[8]
}}}
Choose output prefix (dti_dtk is best or dti_dtk_fixed if using the fixed volume) with full path to where data is saved. Don't forget to create directories to subdivide your data, if you have more than one diffusion scan. For example:

{{{
/autofs/space/vault_007/users/andre_hp/I50_hp_smallsol_100um/mri/trufi_diff/200um/dti_dtk
}}}
Under "Tracking", use the Auto check box for Mask  threshold. The preferred angular threshold for this project is 60, but this can  be altered depending on the project. Select Run.

Trackvis should open automatically and you should be able to visualize tracts.


== Cleanup ==
 * copy all of the scripts you used to process data (converting, averaging etc.) into the scripts/ folder. This just makes it easier for someone else to come in and have all of your scripts in the same place.
 * If you ran any tests/experimental methods on the data, make a 'tests' folder inside wherever you are testing (flash/tests, parameter_maps/tests, etc.) and move the unused files/folders there. Make sure you document what each test was and your opinion of the outcome in NOTES.
 * Make a quick summary section at the top of your NOTES file  listing the most important points and questions you have.
  * List  which volumes are the best for labeling. Jean usually likes to label on  the averages.
  * Labeling is usually done on the mef35_100um_avg.mgz volume. Note if there is a volume with better contrast.
 * Go back to case_status, brains_scanned, and the smallsolenoid data collection and update your entries.

----
= Agenda Items =
 * Block more samples to scan

----
= Notes =
== 10/04/16 ==
 * FOV rotation: try not to rotate unless necessary. Some of the most recent samples scanned were rotated.

== 08/15/16 ==
 * Motion expected on trufi scans, degrees 0 and 180. Are we doing motion correction/is this needed?

== 08/05/16 ==
 * Main protocol updated to include autoscale on flash and tse on this date. Trufi scans were already using autoscale. Cases prior to I42 had been run with autoscale by manually selecting the box under parameters.

== 12/?/15 ==
 * Andre said that he really only needs 10 samples total to get a renewal (5 control 5 AD).
 * 10 is the ultimate goal, but probably will not happen before May

== 11/27/15 ==
 * Scanned I36 sample with autoscale on (previous cases did not have autoscale)

== 11/20/15 ==
 * we want 10 control and 10 AD by May
 * will try to get more hemis for LCN that we can block and also some EC samples specifically for Andre
 * want to downsample the data to see min. resolution needed for structures<<BR>>
  * do labels entirely on the DG and presub for this
 * pack I36 and Andre might scan it over Thanksgiving
 * posterior samples are a last resort

== 9/9/15 ==
 * Submitted an abstract for Clinical Research Day!
  * Abstract can be found [[attachment:AV_CRD_Abstract.pdf|here]]
 * Labeled on I33_hp_smallsol_100um and I37_hp_smallsol_100um/
 * Sectioned I33 and stained for Nissl and ThioS

== 8/24/15 ==
 * the solenoid coil is fixed now
 * andre made some changes they replaced the match with a more stable capacitor
 * andre doesn’t want to change the cable because as long as you tune well with the cord stable then it should be fine

== 8/20/15 ==
 * ''' '''Meeting to discuss processing pipeline. Settled on an overall processing stream and naming convention. Will need to go back and update all cases to ensure consistency.
 * Allison M said that motion in the trufi scans is bad enough that simply concatenating them gives a poor result. She is looking into alternative motion correction strategies.
  * Update (Allison M.- 9/15/15) mri_motion_correct2 didn't work either. the intermediate volumes created (we used these instead of the regular output of the command because that averages together all of the scans) , which should be motion corrected, aren't lined up. We will have to try another motion correction command.
 * Andre is going to take the coil over to Building 75 with Jason Stockman to see if they can get it more stable when tuned.

== 8/21/15 ==
 * Jason Stockman had an intern replace one of the matches on the coil with a more stable capacitor
