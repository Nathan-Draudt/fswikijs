#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.'' '''Index''' 
<<TableOfContents>>

= Offline Reconstruction of Scan Data =
Exvivo data collected with the 32 channel coils on the 7T scanner (Bay 5) is too big for the MRIR to reconstruct because the data overwrites itself on the RAID before the scan finishes, so the raw data must be streamed off of the RAID during scanning and it must be reconned offline.  Below are the steps on how to do this process (assuming all necessary files were already collected) . Instructions for setting up streaming and running the scan can be found at the path below.  Make sure you copy all relevant header and dat files from twix listed in the instructions:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/scanning_instructions/Streaming_instructions.doc
}}}

== Introduction ==
=== Setting up an alias ===
The instructions on this wiki assume you have created the alias 'offline_recon'. Before your first time running an offline recon, add the following to your {{{.cshrc}}} file or {{{.alias}}} file.  Note: You only have to do this once. 
{{{
alias offline_recon 'source /autofs/cluster/exvivo/rock/4/users/hires/scripts/offline_recon/recon_maritza.csh'
}}}

=== Command Architecture ===
All commands will be run with the following format and '''should be run from the subject's parent directory''':

{{{
offline_recon <subcommand>
}}}
subcommands: {{{make_config}}}, {{{mkall}}}, {{{convert_rss}}}

=== Log Files ===
Throughout the offline recon, a file is updated in the scripts directory called: '''status.log'''.  By opening this log you can see who has run which scripts and which scripts have completed running.  So be sure to check this before processing a case someone else has already started. 

== Processing Data ==
=== Data Location ===
The raw data from the scan should be copied directly into: <<BR>>
subject_directory/raw/

The headers should be copied directly into: <<BR>>
subject_directory/headers/

=== Create a Configuration File ===
The first step is to create a configuration file which will contain all the important information about this scan (flip angles, # of echoes, # of channels, # of segments, # of simultaneous channels to reconstruct, etc.) which will be used by the reconstruction scripts to read and process the raw data. 

You can make the configuration file with the command {{{make_config}}}. The output, recon.config, will appear in the directory where you ran the command. It should be run from the subject's parent directory. An example of how to use this command is below:

''Be sure to delete any .dat files that are not going to be used before running this!''

{{{
offline_recon make_config --caseid C1_invivo --user maritza  
}}}

Optional arguments are --flips, --numechoes, --numsegs.  The defaults are (10,20,30), 6, and 8, respectively.  If different scan parameters were collected, specify it on the commandline with these flags.  

You must specify case name (caseid), which is used to name the scripts and the user who is processing the data on launchpad. 


To learn more about {{{make_config}}}, type the following in the terminal:
{{{
offline_recon make_config -h 
}}}

A typical configuration file consists of: required text, followed by a colon, a space, and then its value. Any text followed by a # is ignored by the parser and it just serves as a guideline for the user who's writing the config file. For more information on the parameters in the config file, see ConfigFile.

=== Create Directories & Scripts ===
The command, {{{mkall}}}: <<BR>>
 *Makes the directory tree under subject_parent_directory/recon:  
  *Creates the hierarchical run*==> FA*==> echo* directories  
   *Creates only FA*==>echo*, if there is only one run
 *Creates 'stream-data.cfg' in every flip angle directory, required input for the actual reconstruction step.  
 *Creates all necessary grestream scripts and optcombine scripts in subject_parent_directory/scripts. These are submitted to launchpad.
 *Creates necessary matlab scripts in the scripts directory. 

From the subject's parent directory, run:
{{{
offline_recon mkall
}}}


'''Note: Although the Converting Noise Covariance step is listed much later, it can be done now, in parallel with the Reconstruct Channels step.'''

==== Reconstruct Channels ====
The {{{mkall}}} command should have created the relevant grestream commands in your subject's scripts directory (i.e. grestream_Caseid_200um_FA10).  The script (in the same directory) called source_grestream will use these commands when you run it on launchpad. On launchpad, do the following from the subject's parent directory:

{{{
source scripts/source_grestream
}}}
NOTE: grestream_recon uses about 30GB of memory. The default in the configuration file asks for 40GB of memory.

This creates recon_c00_mag.bin and recon_c00_phas.bin files for all the channels c00 through c30. It will also create the root mean square of all the channels, recon_RSS.bin 

Each gre_stream command can take up to 24 hours to run.

If some of your jobs fail and do not have any error messages to indicate why it failed, delete all your jobs and submit the grestream script again. This is possibly due to there not being enough memory when we request it. Maritza is looking into a fix for this. 

==== Optional step ====
===== Convert RSS to .mgh =====
The RSS (root mean square) files are not the final volumes we use, however, they can be ready to view before the optimally combined volumes are ready. You can check the data quality with the RSS files so you quickly know whether the case needs to be rescanned. But first, you must convert the recon_RSS.bin files .mgh indirectly using MATLAB. This step is relatively quick.

The command below will generate the matlab scripts needed for the conversion. Run it in the subject's parent directory:
{{{
offline_recon convert_rss
}}}

When that finishes, run the two matlab scripts it created on a machine with a lot of memory (i.e. icepuff1, 2, or 3):  
{{{
matlab.new < scripts/convert_rss_mgh.m
matlab.new < scripts/convert_rss_sqrt.m
}}} 

If you collected more than one run, there will be two scripts created per run.  

==== Converting the Noise Covariance ====
This step can be run after the {{{mkall}}} command is run, in parallel with the grestream scripts. 

The {{{mkall}}} command created a script in the scripts dir that converts the noise covariance in the headers dir. Run it in matlab.  Do '''not''' run this on launchpad:
{{{
matlab.new < scripts/write_incov_bin.m 
}}} 

The output will be incov_imag.bin and incov_real.bin in the headers directory. The .bin files should not be moved since the optimal combine python code always looks in this directory (../headers).

==== Optimal Combine of Channels ====
{{{mkall}}} also created optimal combine scripts in the scripts directory, one for each run. These scripts will optimally combine the individual channels (.bin files) for each echo using the noise covariance file converted in the step above. Source the opt combine files for each run (one at a time) on launchpad:
{{{
source scripts/optcombine_C2_200um
}}}

Be sure to wait for the first run is done before starting the next run. Launchpad can only handle one run (3 flips x 6 echoes) at a time.

The output of this step will be the following files within each echo's directory:
{{{
recon_osnr_cpp_mag.bin
recon_osnr_cpp_phas.bin
}}}

recon_osnr_cpp_phas.bin is the phase data and recon_osnr_cpp_mag.bin is the magnitude data. 

==== Convert osnr files to .mgh ====
The {{{mkall}}} command run earlier created the matlab scripts below which will convert the recon_osnr_cpp_mag.bin and recon_osnr_cpp_phas.bin files generated by the previous step to .mgh files. These scripts (found in the scripts dir) must be run on a machine with a lot of memory (i.e. icepuff 1, 2, or 3):

{{{
matlab.new < scripts/convert_osnr_mgh.m
matlab.new < scripts/convert_osnr_mgh_sqrt.m
}}}

There should be two matlab scripts for every run.  

==== Create Parameter Maps ====
Use the recon_osnr_cpp_mag.mgh files for each echo to make parameter maps.
