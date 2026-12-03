#acl ExvivoGroup:read,write,delete,revert All:
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/Offline-Recon.aspx
----
<<BR>>
<<BR>>

'''Index''' <<TableOfContents>>

= Dylan Tisdall's Offline Recon Tools =
Dylan's tools consist of a series of wrapper scripts (recon.py, submit.py, and matlab_template.py). For the most part, you won't interact with these wrapper scripts directly. You'll generally only interact with the {{{offline_recon_oribi}}} or {{{offline_recon}}} commands. For details about the wrapper scripts, please see the relevant section at the end of this wiki.

'''Note''': The number of coil channels and parallel processes is hardcoded in recon.py. If they ever change, that wrapper script will need to be updated.

=== Running an offline recon for the first time ===
If this is the first time you are running this stream, add the following to your .cshrc file:

## {{{
## to run offline recons on launchpad
## alias offline_recon 'source /autofs/cluster/exvivo/rock/4/users/hires/scripts/offline_recon/wrapper_scripts/launchpad_scripts/setup.csh'
{{{
# For running offline recons on oribi (the streaming computer)
# calls the binaries compiled on oribi and runs (w. scheduler) directly on oribi.
# NO LONGER SUBMIT TO THE ORIBI QUEUE ON LAUNCHPAD!
alias offline_recon_oribi 'source /autofs/space/oribi_001/users/streaming/offline_recon_oribi/setup.csh'
}}}
== Command & Flags ==
To run a case you must be in the subject's directory on oribi (and on launchpad if using launchpad scripts).

Running {{{offline_recon_oribi}}} or {{{offline_recon}}} (if using launchpad) will process the data using the defaults throughout the entire stream.

To see options, run {{{offline_recon_oribi -h}}}. The options and defaults are also listed below. All flags are optional:

 * {{{--flips, -f FLIP_ANGLES}}} : list flip angles separated by commas (the default is {{{10,20,30}}}). Note: if you ran 10, 20, 30 but not in that order, you have to specify the order here.
 * {{{--numechoes, -e NUMECHOES}}} :  (the default is 6)
 * {{{--numsegs, -s NUMSEGMENTS}}} : (the default is 8) This is the number of segmentation for a scan. For instance, if you stream a scan in 4 segments (seg0of3, seg1of3, seg2of3, and seg3of3), the numsegs value should be set to 4.
 * {{{--stages STAGES}}} : list recon stages to execute (default runs all stages). Chose from the following staages: "cov" = perform the covariance matrix estimation,"planIFFT" = plan the iFFT for convert_FLASH_hybrid_to_image,"strip" = strip the FLASH files to hybrid file,"hybridToImage" = convert the hybrid files to channel images,"combine" = combine the channel images into final images.
 * {{{--runs2process RUNS}}} : (default processes all runs)
 * {{{--flips2process FLIPS}}} :  (default processes all flip angles)
 * {{{--output, -o OUTPUT}}} :     (default is the current directory)
 * {{{--queue, -q QUEUE}}} :        oribi is the only queue when run on oribi, and thus the default there. Can be used to specify a launchpad queue if using those scripts on launchpad.
 * {{{--local}}} :                   saves commands locally to the scripts dir, instead of submitting them to oribi (or launchpad). This is useful if you want to process on nike or another computer besides oribi (or launchpad)
 * {{{--phasestab PHASESTAB }}} : must be used with phase stabilizaton data (default is to not run this flag). If using the flag, specify 'output' (output phase stabilization info) or 'ignore' (ignore phase stabilization info).
 * {{{--phasenav PHASENAV }}} : phase navigator periodicity value from scanner. Must be used when passing phase navigator data.
 * {{{--readout READOUT}}} :                (default takes value from header) This flag can be used to bypass the error message "Error: command line asserted xxxx samples in each readout, but input file claims yyyy". If this error occurs, re-run with the option {{{--readout yyyy}}}.
 * {{{--nonwhitened, --nw}}} :       create mgh files using the non-whitened (rms_image.image) files (default: mgh files created from whitened_rms_image.image files)

== Directory Structure Assumptions ==
 * offline_recon_oribi assumes all the raw data .dat files are located in a folder called {{{raw}}} in your subject's directory.
 * offline_recon_oribi assumes that the header and coil covariance file are stored in a directory called {{{headers}}}, also in your subject's directory.
 * Output files get stored in: ./mri/FA${fa}
 * Launchpad pbs files get stored in: ./scripts/launchpadIO

== Example command (for oribi) ==
The following command is an example of how we most commonly run a case through the entire recon stream:

{{{
offline_recon_oribi --numechoes 6 --numsegs 8
}}}
== Example command (for launchpad) ==
'''If using launchpad scripts (and running on launchpad), please submit jobs for only one flip angle/run at a time, to avoid issues with having too many jobs on launchpad.'''

Give offline_recon_oribi all the flips for the scan with the {{{--flips}}} flag, and choose only the one you want to process with #the {{{--flips2process}}} flag. For example, if you have a scan with flips 10, 20, 30 and a second run of flip 20, and want to process just flip 30, run:

{{{
offline_recon_oribi --flips 10,20,30,20_run2 --numechoes ECHOES --numsegs SEGS --flips2process 30
}}}
Be sure that the {{{flips}}} are given in the order that they were ran in the scan (so that the correct {{{.dat}}} files are used).  Also, if there is more than one run of a flip angle, be sure to give different names for them with the {{{--flips}}} flag (like above, where flip angle 20 was scanned twice, and 20 and 20_run2 were given to {{{--flips}}}).

Additionally, if you get an error regarding ".dat files not being divisible by number of segments" make sure that you've moved your START/STOP .dat file to archives directory (create this) and make note of it in NOTES.

## There is a development version of offline_recon, which can be ran with the following alias:
## {{{
## alias off_rec_dev 'source /autofs/cluster/exvivo/rock/4/users/hires/scripts/offline_recon_dev/setup.csh'
## }}}
## This version works the same as offline_recon, and has the same command lines options as above.  Any new options or features will be tested out there, before being merged with the normal offline_recon code.
= After offline_recon completes =
== Create .mgh Files ==
Running {{{offline_recon_oribi}}} will create a convert2mgh matlab script for each flip angle you've specified (i.e. convert2mgh_FA20.m) and save it in the scripts dir of your subject's directory. After the offline recon is complete (*whitened_rms_image.image files exist for each echo of each flip angle), run these matlab scripts to convert the .image files to .mgh files.

Before running matlab, make sure you have ssh'd to oribi and sourced !FreeSurfer (because the scripts use save_mgh, a matlab function provided by !FreeSurfer).  Below is an example of how to run a script using matlab:

{{{
matlab.new < convert2mgh_run1_FA10.m
}}}
Check each .mgh file. Make sure each one looks okay and make notes in the NOTES file about the quality (gm/wm contrast, artifacts, etc.).

== Modify the Scan Headers ==
Each .mgh file header will have the same exact scan parameters (TR/TE/FA) as the single scan header file (.hdr) in the headers folder that you saved off of twix at the beginning of the scan.

Since we only save one header file from the first scan, all of your .mgh files now have the same headers. To make sure the .mgh files have the correct TR, TE and FA, you will need to modify the individual headers with information from the scan protocol. Run mri_info on the output .mgh files to check these values.  Most likely, the TR will be correct for all scans, but the TE and FA will only be correct for the first echo of the first scan that was run. Look at the scan protocol to find the correct TE values for each echo of the scan, and correct all the parameters of each individual mgh file using mri_modify:

{{{
mri_modify <-tr recoverytime> <-te echotime> <-fa angledegree> involume outvolume
}}}
You can always run mri_modify --help for more information on the flags.

You can use this script to modify all the headers for your .mgh files, so there is no need to run the {{{mri_modify}}} command individually for each .mgh file.

{{{
/autofs/space/andromeda_001/users/lcn/processing_scripts/modify_headers_jn.csh
}}}
USAGE:  {{{modify_headers_jn.csh  /absolute/path/to/offline_recon/mri/directory}}}

Modifies the headers of all .mgh files in the specified FA subdirs. You will need to edit the values for tr/tes/flips in your copy of the script to match your protocol. These values can be found in the protocol.pdf saved for each scan. '''NOTE:''' Be sure to use the absolute file path to the mri directory. 
Script expects the file naming convention for flips directories to be: 'FA' followed by a number [_notes]. '''Do not include 'FA' in the list of flip angles.''' Example: FA20_neg_run1 is a valid name, run1_FA20 will throw an error. 
Script expects .mgh file naming conventioin to be echo?_whitened_rms.mgh, to change this, edit line 44 of the script. Represent the echo number in the file name as '${i}'. 
Example: for non-whitened rms files, change line 44 from:
{{{
set command = "mri_modify -fa ${flip} -tr ${tr} -te ${te} echo${i}_whitened_rms.mgh echo${i}_whitened_rms.mgh"
}}}

to be:
{{{
set command = "mri_modify -fa ${flip} -tr ${tr} -te ${te} echo${i}_rms.mgh echo${i}_rms.mgh"
}}}
'''NOTE:''' Be sure to change both the input and output files for mri_modify to be the same, or you will create a new output files with that naming convention.

Example use:

Copy the script to your case's scripts directory.
{{{
cp /autofs/space/andromeda_001/users/lcn/processing_scripts/modify_headers_jn.csh /path/to/scripts/directory
}}}

Then open the script and edit the values for tr/tes/flips on lines 14-16. For a TR 45ms, TEs 7ms, 15ms, 23ms, 31ms and FAs 10,20,30 these lines would read:
{{{
set tr = 45				#Relaxation Time
set tes = (7 15 23 31)			#Echo Times
set flips = (10 20 30)	                #Flip Angles
}}}

Finally, in the scripts directory, run the script with:
{{{
./modify_headers_jn.csh /absolute/path/to/offline_recon/mri/directory
}}}
'''NOTE:''' You can run the script in any directory

Be sure to check the .mgh files after running {{{mri_modify}}} on them using {{{mri_info}}} to make sure the updated headers are correct!

== Create Parameter Maps ==
After the headers are correctly modified, use the .mgh files from each echo to make parameter maps. ssh to oribi (if not already on it) and navigate to the directory where you can see all of the folders for each individual flip angle (FA10, FA20, FA25 etc.). Make sure you have already created the {{{parameter_maps}}} directory where the output will go. Then submit a job that calls {{{mri_ms_fitparms}}}, specifying the paths to each .mgh echo file and the output location ({{{parameter_maps}}}). ''' An example command is below:'''

{{{
 pbsubmit -n 3 -f -m <USER> -c "mri_ms_fitparms -n 0 FA10/echo?_whitened_rms.mgh \
 FA20/echo?_whitened_rms.mgh FA30/echo?_whitened_rms.mgh parameter_maps/"
}}}
 * In this example, there are three paths given for the three different FAs (10, 20 and 30). Each FA had multiple echoes, so the "?" symbol allows you to call all of the echo files while listing only one path
 * The {{{-n 3}}} argument specifies the amount of memory and CPUs the job needs. For more information on calculating this value, see the section titled''' "Memory Requirements for Parameter Mapping and Averaging On Nike"'''
 * The output is stored in the directory "parameter_maps," which you should create before running this command
 * If running on launchpad, you can use -q flag to specify launchpad queue

'''NOTE: we no longer use the -cubic flag, as it was causing distortions''' — effective Summer 2020

Check the parameter maps and make notes in the NOTES file about each file (gm/wm contrast, artifacts, etc.). Indicate which map has the best contrast.

Take snapshots of the parameter maps, following the instructions [[ExvivoDataCollection#Snapshots|here]].

## {{{
## pbsubmit -q nike -n 3 -f -m <USER> -c "mri_ms_fitparms -cubic -n 0 FA10/echo?_whitened_rms.mgh \
## FA20/echo?_whitened_rms.mgh FA30/echo?_whitened_rms.mgh parameter_maps/"
## }}}
## * In this example, there are three paths given for the three different FAs (10, 20 and 30). Each FA had multiple echoes, so the "?" symbol allows you to call all of the ##files with one path
## * The '''-q''' flag sets the queue to nike, so the jobs run on that machine instead of on the launchpad cluster
## * The '''-n 3''' argument specifies the amount of memory and CPUs the job needs. For more information on calculating this value, see the section titled''' "Memory ##Requirements for Parameter Mapping and Averaging On Nike"'''
## * The output is stored in the directory "parameter_maps," which you should create before running this command
== Delete Intermediate Files ==
Save the following files (marked with X), deleting the other intermediate files generated by the offline_recon processing steps, depending on the category of the case you are processing:
||<tablewidth="549px" tableheight="228px"style="text-align:center" |2>'''Case Type''' ||||||||||<style="text-align:center">'''Files to Save''' ||
||Raw ||Hybrid ||Complex ||Image ||MGH ||
||Normal (including TBI) scans ||<style="text-align:center"> ||<style="text-align:center"> ||<style="text-align:center"> ||<style="text-align:center">X ||<style="text-align:center">X ||
||Semi-special scans ||<style="text-align:center"> ||<style="text-align:center"> ||<style="text-align:center">X ||<style="text-align:center">X ||<style="text-align:center">X ||
||Very special scans ||<style="text-align:center">X ||<style="text-align:center"> ||<style="text-align:center"> ||<style="text-align:center">X ||<style="text-align:center">X ||




'''NOTE: '''Why we save the complex images instead of hybrid ones for semi-special cases...

We save the complex image files (NOT hybrid) for semi-special cases because the complex images have more math calculated for them and allow you to view an image, compared to the hybrid files, and both are identical in size.  It's possible to average differently using complex_images, but otherwise there is not much else you can do with complex_images over .image or .mgh files.
||<tablewidth="844px" tableheight="142px">Normal scans ||EXC008, EXC010, EXC011, EXC015, LETBI_001, LETBI_002 ||
||Semi-special scans ||EXC012 (not positive why saved complex), ||
||Very special scans ||EXC004, ||




== Finishing Up ==
1.  If you ran any  tests/experimental methods on the data, make a "tests"  directory inside  wherever you are testing (flash/tests/,  parameter_maps/tests/, etc.) and move the unused files/folders there.  Make sure you document what each test was for and your opinion of the   outcome in NOTES.

2.  Make a quick summary section at the top of your NOTES file listing the  most important points and questions you have (if any).

3. Go back to brains_scanned, case_status, and the scan log and update your entries.

4. Creating space on Oribi <<BR>>

a. Trim down the dataset for your scan (see "Delete Intermediate Files" section above). Delete the raw/* scans for every scan except very special scans. Delete the mri/*/*.hybrid scans for all scans. Delete the mri/*/*.complex_image scans for scans that are not semi-special (email the related PI's to check on how important your scan is).

b. Transfer your scan to an appropriate storage space related to the project which you scanned for. Create a symlink in /autofs/space/vault_006/exvivo/rock/4/users/hires for your sample ID to wherever the data is stored.

c. Delete it from Oribi

d. Run "df -h" to see how much space is available on oribi:/local_mount/space/oribi/1. At least 10TB are needed to stream a 150um scan. Around 25TB are needed for the scan to be processed afterwards before trimming down and transferring elsewhere. In total, we have ~95TB on Oribi.

----
= Description of the Wrapper Scripts & FLASH Recon Tools =
A set of recon software is available in /autofs/cluster/exvivo/rock/4/users/hires/scripts/offline_recon that should allow users to reconstruct FLASH scans from meas.dat files created either via streaming or via TWIX. The core of the system is a set of compiled executables that should be able to run on any system with sufficient resources (in particular, these programs like to have a lot of RAM). Each of these executables handles one part of the reconstruction pipeline. In order to simplify the system for users, example wrapper scripts have been written in Python to handle scheduling and job submission to the Martinos Center compute cluster (although they should work with any system that supports qsub). It is expected, however, that these Python scripts may need to be expanded and/or rewritten to handle different use cases.

Comments, concerns, or questions about this recon toolchain should be directed to Dylan ( tisdall@nmr.mgh.harvard.edu ).

== Wrapper Scripts ==
=== recon.py ===
'''Note''': The number of channels and parallel processes is hardcoded in recon.py in case they ever need to be changed.

=== submit.py ===
This module is loaded to access its single method, submit_process(), which provides a direct interface to job submission via qsub that is slightly more powerful than pbsubmit, but still simpler than qsub.

=== matlab_template.py ===
This module provides an object, convertmgh, that has a function, generate matlab, that can generate MATLAB code given some parameters.  The required object parameters are headerfile, outputdir, numechoes-1.  This class is used to automatically generate convert2mgh scripts for each case.  When you run: {{{recon.py --stages combine}}}, these scripts will automatically be created in your subject's scripts directory.  Once the *rms_image.image files are created for each flip angle/echo, ssh into one of the icepuffs and run the scripts.  The output images will be created in the corresponding directories.

On 13 July 2015, a fix was added so that offline recon'd images are no longer mirrored compared to online recon'd images.  This code performs "a list-reverse along all three axes; no interpolation", so nothing is lost when applying this fix; voxels are also shifted by one place in order to make the offline recons (which use ifft) match DICOMs which use fft. See ExvivoHistory for more information.

An example command to run the script:

{{{
matlab.new < convert2mgh_run1_FA10.m
}}}
 . '''*** Note:  Beginning mid November 2014, running the convert2mgh MATLAB script converts the whitened_rms_image.image files to mgh. ''' '''*** You need to source freesurfer in the same terminal before launching MATLAB because the scripts use the save_mgh matlab function which is a part of the freesurfer distribution.''' '''*** Run these MATLAB scripts on one of the icepuff machines'''

http://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/icepuffs.php

https://mail.nmr.mgh.harvard.edu/mailman/listinfo/icepuff-users

== Core Binary Executables ==
All of the binary executable recon tools can be called with --help to see a full list of command-line options and descriptions of what they do. None of the binary executables take configuration files; all of the information they need (e.g., imaging dimensions, segment sizes, number of channels, number of echoes, etc.) is passed to them via command-line arguments. If you would like to have a recon system with configuration files, you should parse them in Python and then call the underlying executable with the correct command-line arguments.

Many of these executables produce multiple kinds of output if desired. If you do want multiple outputs (e.g., if you want both the RMS combined channels, and the prewhitened RMS combined channels), it is far more efficient to run the executable once and specify both output arguments, rather than running it two times each with a different output argument.

=== strip_CoilCovariance_measdat ===
This takes the meas.dat file created by the !CoilCovariance sequence (and normally copied via TWIX), and converts it into two different output files, depending on command line options:

 1. (if an output path is given with --raw-output) raw measurements as 64-bit complex values, and
 1. (if an output path is given with --covariance-matrix-output) estimated channel-wise covariance matrix of the zero-mean, channel-wise correlated, circular complex Gaussian noise that is assumed in measurement, stored as 32-bit floats.

In general you will just want the estimated channel-wise covariance matrix, as it's useful when combining channels later on.

This program supports a --paranoid option which causes it to check for inconsistencies between the command line arguments and what's in the file. If we had an really fast hard drive, then you might see performance gains by running without --paranoid. In general, since our hard drives are the bottleneck in processing, you should always run with the --paranoid option in order to catch errors earlier.

This program takes a --mem argument that puts a loose cap on how much memory it should use. Please be generous with this, but don't offer more memory than you actually have physical memory in the system. On the cluster, 1 GB is a good number to try. Its generally good to ask the scheduler for 1 GB more virtual memory space than you've given as the --mem argument, as this is only a rough suggestion and not a hard limit for strip_!CoilCovariance_measdat. On the cluster, that would mean that you use --mem 1GB but ask the scheduler for 2GB of virtual memory space.

=== strip_FLASH_measdat ===
This takes the meas.dat file of a FLASH segment (or a complete FLASH scan if it has only one segment), and converts in into three different output files, depending on command line options:

 1. (if an output path is given with --raw-output) one file per echo and per channel containing raw measurements stored as 64-bit complex values, and
 1. (if an output path is given with --hybrid-output) one file per echo and per channel containing measurements that have been inverse Fourier transformed in the readout and partition directions and had the readout oversampling clipped, stored as 64-bit complex values.
 1. (if an output path is given with --phase-stability-output) one file per channel containing the raw phase stability measurements.

If a scan with phase-stabilization scans is being reconstructed, you must pass wither --phase-stability-output or --ignore-phase-stability to strip_FLASH_measdat, so that it knows what to do with the phase-stabilization data.

If a segmented FLASH scan is being reconstructed, one execution of strip_FLASH_measdat is required for each segment, but they will all have the same --hybrid-output argument (let's call it output.hybrid). Each strip_FLASH_measdat updates just the portion of output.hybrid associated with its segment. When all the strip_FLASH_measdat processes are done executing, output.hybrid will contain the correctly aligned hybrid-spatial/frequency data for all the segments. However, since each execution of strip_FLASH_measdat only updates part of the output.hybrid file, it is important that this file not exist already when you're starting reconstructions. If this file exists from a previous reconstruction attempt, data may end up corrupted. Make sure you delete output.hybrid (or whatever you're calling your hybrid output file) before starting reconstruction.

Note that when multiple echoes and/or channels exist in the data, the output paths are actually output path format strings: they must contain %c and %e into which the channel and echo number will be substituted in order to generate the filename for each channel and echo of output.

This program takes a --mem argument that puts a loose cap on how much memory it should use. Please be generous with this, but don't offer more memory than you actually have physical memory in the system. On the cluster, 15 GB is a good number to try. Its generally good to ask the scheduler for 2 GB more virtual memory space than you've given as the --mem argument, as this is only a rough suggestion and not a hard limit for strip_!FLASH_measdat. On the cluster, that would mean that you use --mem 15GB but ask the scheduler for 17GB of virtual memory space.

This program is parallelized and takes a --threads argument to tell it how many CPUs it can use. This should be the same as the number of CPUs available (on the cluster: the number of CPUs you request from the scheduler). The more the better. Note, asking for all 8 CPUs on the cluster can leave you waiting in the queue for a long time. I generally ask for 7 CPUs (and thus pass --threads 7 on the command line) and get a node very quickly.

This program supports a --paranoid option which causes it to check for inconsistencies between the command line arguments and what's in the file. If we had a really fast hard drive, then you might see performance gains by running without --paranoid. In general, since our hard drives are the bottleneck in processing, you should always run with the --paranoid option in order to catch errors earlier.

=== convert_FLASH_hybrid_to_image ===
This takes each of the 64-bit complex-valued hybrid-spatial/frequency files output by strip_FLASH_measdat and (if --output is specified) converts it into a 64-bit complex-valued image volume for the same channel and echo. There will be one execution of convert_FLASH_hybrid_to_image for each combination of echo and channel. Thus, a 31-channel, 6-echo scan will have 31 * 6 = 186 individual image volumes, each created by a separate execution of convert_FLASH_hybrid_to_image.

This program is parallelized and takes a --threads argument to tell it how many CPUs it can use. This should be the same as the number of CPUs available (on the cluster: the number of CPUs you request from the scheduler). The more the better. Note, asking for all 8 CPUs on the cluster can leave you waiting in the queue for a long time. I generally ask for 7 CPUs (and thus pass --threads 7 on the command line) and get a node very quickly.

This program performs a very large parallelized inverse fast Fourier transform (iFFT). When convert_FLASH_hybrid_to_image first starts, it attempts to determine the fastest way to perform this operation by trying several different methods; this can take several minutes. This planning stage generates knowledge about how to perform iFFTs, that is called "wisdom". This "wisdom" can be saved out in a file; it can also be loaded back in by subsequent executions of convert_FLASH_hybrid_to_image which then don't have to spend any time planning (this saves a *lot* of time over a full recon). This saves a lot of time. In general you should run convert_FLASH_hybrid_to_image once without any --input or --output arguments but with --ifft-wisdom set to the file that will store the "wisdom" and --save-ifft-wisdom. This execution of convert_FLASH_hybrid_to_image will plan the iFFT, learn how to do it fast, and store that "wisdom" in the file you passed to --ifft-wisdom. When you actually want to reconstruct your hybrid data files, you can then call convert_FLASH_hybrid_to_image with --input and --output files, and the same argument for --ifft-wisdom to take advantage of all the planning that was done previously. Note that "wisdom" is only useful for subsequent reconstructions with the same image volume dimensions and number of threads. If you try to use an --ifft-wisdom file that contains "wisdom" for an iFFT with different dimensions or a different number of threads, then each run of convert_FLASH_hybrid_to_image will have to redo the plan itself, and this will be much slower.

This program requires at least as much memory as the size of the file you pass it as --input (or, if you're just planning the iFFT, it needs as much memory as the size of the file you will pass subsequent runs as --input). Make sure you request this much virtual memory from the cluster scheduler, plus 2GB extra of headroom to be safe.

Once you have converted the hybrid files into image files, you can safely delete the hybrid files to save space.

=== combine_channels ===
This merges together the multiple channels of a single echo (specified via --input) and outputs two different files depending on command-line options:

 1. (if an output path is given with --rms) the voxel-wise RMS combination of the channels, stored as 32-bit floats, and
 1. (if an output path is given with --whitened-rms and an input covariance matrix is specified with --covariance-matrix) the voxel-wise pre-whitened RMS combination of the channels, stored as 32-bit floats.

In general, the argument to --covariance-matrix should be the path to the matrix file output by strip_!CoilCovariance_measdat (i.e., the same argument as was used earlier for --covariance-matrix-output).

This program takes a --mem argument that puts a loose cap on how much memory it should use. Please be generous with this, but don't offer more memory than you actually have physical memory in the system. On the cluster, 15 GB is a good number to try. Its generally good to ask the scheduler for 2 GB more virtual memory space than you've given as the --mem argument, as this is only a rough suggestion and not a hard limit for strip_!CoilCovariance_measdat. On the cluster, that would mean that you use --mem 15GB but ask the scheduler for 17GB of virtual memory space.

----
= Troubleshooting =
Various problems have occurred in offline recon processing, which have mostly been addressed with changes to the offline_recon_dev code.

== Corrupted files ==
When scanning EXC004 at 100um, one of the disks of the original 30TB !LaCie RAID failed.  The data was transferred off the RAID and used for offline_recon processing. However, some of the segments were corrupted, leading to errors in the strip stage. The jobs will be submitted to launchpad, but will end immediately and leave a message in the stderr file. This will say something strange, like {{{"Error: expected to read data for channelID 22 (channel index 22) but found data for channelID 16384."}}}.

After rebuilding the RAID, and retransferring and reprocessing the data, this error dissappeared.

== Readout error ==
Some scans (such as $HIRES/C2/C2_32chexvivo_200um) have an error similar to this during the strip stage during the offline_recon processing:

{{{
Error: command line asserted 1940 samples in each readout, but input file claims 1936
Unexpected MDH:
loopcounter.line: 0
loopcounter.acquisition: 0
loopcounter.partition: 0
loopcounter.echo: 0
loopcounter.phase: 0
loopcounter.repetition: 0
loopcounter.set: 0
loopcounter.seg: 0
loopcounter.ida: 0
loopcounter.idb: 0
loopcounter.idc: 0
loopcounter.idd: 0
loopcounter.ide: 0
channelId: 0
scanCounter: 1
samplesInScan: 1936
usedChannels: 31
kSpaceCentreColumn: 968
kSpaceCentreLineNumber: 390
kSpaceCentrePartitionNo: 352
}}}
The exact reason for this issue is unknown.  Andre theorizes that it is related to the base resolution not being a "good" power of 2, causing the scanner to have lines of k-space that it doesn't know what to do with.  The header gets written with the base resolution that is seen in the scan protocol, but the data is saved with a different number of readout lines.  In the example above, the base resolution for the scan was 970 (1/2 the number of samples asserted by the command line, which is read from the header in offline_recon processing).  However, the scanner effectively saved the data as if the base resolution was 968 (a "better" power of 2).  This problem shouldn't cause any noticeable degradation of image quality.

To get around this problem, a --readout flag was created for offline_recon.  Simply pass the flag with the number that the input file claims at the end of the normal offline recon command ({{{--readout 1936}}} for this case), and the offline_recon should run fine.

== Launchpad issues ==
Initially, the offline_recon submission code asked for 5 or 7 CPUs. This causes very long wait times before the jobs start running, and can even bring launchpad to a standstill if there is higher than normal use (such as before ISMRM or HBM).  As such, the submission script was changed to request a number of CPUs based on the size of the volume.  The default job on launchpad is allocated 1 CPU and 7gb RAM. offline_recon jobs use ~15gb, depending on the size of the input, so 2-3 CPUs can be requested with this memory requirement. Since much of the time after submission is spent waiting for the jobs to begin running or on I/O, this shouldn't affect overall time for the jobs to complete too much.  Dylan's code takes a flag for number of threads (which should be equal to the number of CPUs requested from launchpad), but I/O can't take advantage of multithreading.

offline_recon can also be processed on local computers (such as vermis, nike or potenitally ruby and topaz). This can save a great deal of time if jobs are stuck in the Q state on launchpad due to high volume, and is particularly useful for the planIFFT, strip and combine stages due to their relatively low number of computational processes (the large number of hybridToImage processes per run makes launchpad useful for this stage).  The {{{--local}}} flag will save all the offline_recon commands to the scripts directory, without submitting them to launchpad.  These can be ran individually on a powerful computer:

{{{
bash <stage_name_FAname.pbs>
}}}
== Memory Requirements for Parameter Mapping and Averaging On Nike ==
We use Nike to create parameter maps and averages because it has a large amount of RAM and can handle big data sets. To submit your job to nike, specify the nike queue in your pbsubmit command on launchpad (-queue nike). The amount of memory you need to create parameter maps and averages can vary depending on how big the files are and how many you need to read in. If you do not ask for enough memory when submitting your job to launchpad, the job will reach a memory limit and quit. This section will show you how to calculate the amount of memory to ask for when you submit a job.

You can control the amount of virtual memory and CPU's you ask for via the''' -n''' flag in the pbsubmit command. The default if you do not include the flag is to use '''-n 0''' which  gives you 23GB and 1CPU on''' nike'''**(see below for important notes on defaults for other launchpad queues). The max -n is 22, and doing -n 22 will mean you want all slots on nike and will have all the memory and CPUs for your job.

How do you know how much memory your job is going to use? A few examples were tested and calculated for you below.

=== 150um Hemi Data: ===
Memory requirements were investigated for making parameter maps with data from '''/autofs/cluster/exvivo/I39_rh_32chexvivo_150um '''by increasing the value of -n 4 until the job ran to completion. The successful command for this job is below:

{{{
pbsubmit -q nike -n 7 -f -m aniv -c "mri_ms_fitparms -cubic -n 0 FA10/echo?_whitened_rms_mod.mgh \
FA20_run1/echo?_whitened_rms_mod.mgh FA20_run3/echo?_whitened_rms_mod.mgh FA20_run4/echo?_whitened_rms_mod.mgh \
FA20_run5/echo?_whitened_rms_mod.mgh FA30_run1/echo?_whitened_rms_mod.mgh FA30_run2/echo?_whitened_rms_mod.mgh \
parameter_maps/pmaps_4runs_FA20/"
}}}
There were 7 runs included in the mri_ms_fitparms command. Each run had 4 echoes, and each echo file was 2.9GB. This was a total of 28 files, and a total size of 81.2GB .

Running jobinfo on the job after it completed revealed the actual resources used on nike:

{{{
JOB INFO FOR 9880002:
        Queued on 07/02/2015 09:32:53
        Started on 07/02/2015 09:32:54
        Ended on 07/02/2015 14:18:58
        Run on host
        User is aniv
        Cputime: 04:33:14
        Walltime: 04:46:04 (Limit: 96:00:00)
        Resident Memory: 111134660kb
        Virtual Memory: 112221268kb (Limit: 161gb)
        Exit status: 0
}}}
the -n 7 part of the initial command specified 161GB of memory (remember each -n is 23GB), but the job only used 112.221268GB of vmem. That means the command could have been run with -n 5 (23GBx5=115GB) and still completed.

To figure out how much memory is used by each run, you divide the total vmem by the number of runs:

{{{
112.221268GB/7runs = 16.031609714GB vmem per run
}}}
Future data collected at 150um should be around the same size per file, so you can use this number to calculate the correct -n value.

=== 200um Whole Brain Data: ===
-n values were estimated for''' /cluster/exvivo/rock/4/users/hires/M002/M002_lh_32chexvivo_200um/''' using the 150um notes (above) as a reference. The initial command was:

{{{
pbsubmit -q nike -n 3 -f -m aniv -c "mri_ms_fitparms -cubic -n 0 FA10/echo?_whitened_rms_mod.mgh \
FA20/echo?_whitened_rms_mod.mgh FA30/echo?_whitened_rms_mod.mgh parameter_maps/"
}}}
Each run had 4 echoes, and each echo was only 2.0GB. Each run of the 150um data was 2.9GB, so it made sense that using the 150um values as a starting point would probably cover the memory requirements.

3 runs at 150um would be:

{{{
(16.031609714GB/1run) x (3runs) = 48.094829142 GB vmem for the whole job
}}}
{{{
JOB INFO FOR 10571003:
        Queued on 12/07/2015 07:50:44
        Started on 12/07/2015 07:50:46
        Ended on 12/07/2015 09:05:56
        Run on host
        User is aniv
        Cputime: 01:13:59
        Walltime: 01:15:10 (Limit: 96:00:00)
        Resident Memory: 42477744kb
        Virtual Memory: 43493592kb (Limit: 69gb)
        Exit status: 0
}}}
After running jobinfo, it was clear that the job only used 43.493592GB of vmem. So each run of the 200um data actually needed:

{{{
43.493592GB/3runs = 14.497864GB vmem per run
}}}
Based on these numbers, the job could have been run with -n 2 (46GB).

'''** It is important to note that the default values for -n are different for  nike than they are for the rest of the launchpad queues because nike  has a lot more memory available. As mentioned previously, on nike each  -n gives you 23GB vmem and 1CPU. For all other launchpad queues, each -n gives you 7GB vmem and 1CPU. It is a good idea to make sure you know the increments for your launchpad queue before specifying higher -n values. '''

== Phase stabilization ==
Dylan changed his binaries to handle phase stabilization data.  Phase stabilization is an option that can be checked on at scan time, which was thought to be able to help with the warmup issue seen in  hi-res streaming scans (see ExvivoHistory).  However, preliminary results from Jon's analysis of this data doesn't yield any improvement to the warmup runs.  This may be because the normal streaming protocol uses multiechoed scans.  Phase stabilization can be thought of as an extra echo acquired at the end of each scan line, so this seems to only be able to help the last echo while making the first echo worse.

The {{{--phasestab}}} option needs to be used if processing phase stabilization data.  To ignore the extra information from phase stabilization, use {{{--phasestab ignore}}}.  To output the data, use {{{--phasestab output}}}.  If one of these options isn't used, the strip processes will end in error.

== Processing data without CoilCovariance data ==
If a !CoilCovariance scan wasn't acquired, use the option {{{--nonwhitened}}} (or {{{--nw}}}).  This will automatically skip the cov stage, and won't produce {{{whitened_rms_image.image}}} files. Additionally, the {{{convert2mgh*.m}}} files will use the {{{rms_image.image}}} to produce {{{.mgh}}} files, instead of the default {{{whitened_rms_image.image}}}.
