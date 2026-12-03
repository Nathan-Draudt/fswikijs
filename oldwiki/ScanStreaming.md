#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''

'''Index''' <<TableOfContents>>

= Scan Streaming =

Exvivo data collected with the 32 channel coils is too big to recon online so it must be reconned offline.  Below are the steps on how to do this process (assuming all necessary files were already collected) .

== Introduction ==

=== Setting up terminals ===
The exvivo recon process uses the Python package in the NMR center and some python scripts.  Before one can begin running the scripts, they must activate scientific python by running the following command in each new terminal:

{{{
source /usr/pubsw/packages/python/2.6/scientificpython/bin/tcsh_activate
}}}

Additionally, the scripts are all located in the same path so one must add the path where the code resides:

{{{
setenv PATH ${PATH}:/autofs/space/monster_003/users/krish/streaming/code/
}}}

The path to use when executing the script recon.py:

{{{
setenv KPATH /autofs/space/monster_003/users/krish/streaming/code/
}}}

For every terminal you open up inside launchpad you will also need to copy the following:

{{{
setenv PIRTK /space/pingpong/1/users/twitzel/projects/pirtk
source $PIRTK/mgh_environment/init_launchpad_mkl.csh
}}}

=== Configuration File ===

To run the scripts necessary for the offline recon, a YAML (Yet Another Markup Language) formatted configuration file needs to be written for the recon.  There are a number of variables which the program expect.  The file should be saved with a new relevant to the scan -e.g. stagTE_6e_200um.config

A typical configuration line consists of: required text, followed by a colon, a space, and then its value

Example:

{{{
parameter: 31
}}}

Any text followed by a # is ignored by the parser and it just serves as a guideline for the user who's writing the config file


There are two sample configuration files provided below, copy the one that is most similar to your data and make sure to change all necessary info to make the file work for your data.  Save the file in your subject's directory with the relevant name.  For more information on the parameters in the config file, see ConfigFile

==== Sample Configuration Files ====

stagTE_8e_500um.config:

{{{
# base config
recon_basename: stagTE_8e_500um

# pirtk configuration
# ---
pirtk_path: /space/pingpong/1/users/twitzel/projects/pirtk
init_script: /space/pingpong/1/users/twitzel/projects/pirtk/mgh_environment/init_launchpad.csh


# Path information
# ---
root_dir_output: /autofs/cluster/exvivo/T2_bay5_200um/recon/stagTE_8e_500um
raw_files_path: /autofs/cluster/exvivo/T2_bay5_200um/raw/
header_file: /autofs/cluster/exvivo/T2_bay5_200um/headers/meas_MID271_meflash_8e_500um_30deg_FID13996.hdr
noise_cov_file: /autofs/cluster/exvivo/T2_bay5_200um/headers/meas_MID43_noise_cov_FID13768.dat

# Data Parameters Information
# Note that maintaining indendation is important
# the indendation space (2 characters) is not important.
# just have to be consistent
# ---
data_parameters:
  NoOfChannels: 31
  IdxOfFirstChannel: 1
  NoOfEchoes: 8
  NoOfSegments: 1


# Runs information
# outer loops represents the runs
# inner loop has flip angles and the header: datafile corresponding to them
# if the data is split into segments, give the datfile of each segment
# in a new line preceded with a '-' character. and make sure it's indented.
# ---
runs:
  1:
    5:
      - Brain_11_07_31_04_06_11.dat
    10:
      - Brain_11_07_31_14_48_16.dat
    15:
      - Brain_11_07_31_15_30_08.dat
    20:
      - Brain_11_07_31_16_12_32.dat
    25:
      - Brain_11_07_31_16_55_11.dat
    30:
      - Brain_11_07_31_17_37_38.dat

  2:
    5:
      - Brain_11_07_31_18_20_23.dat
    10:
      - Brain_11_07_31_19_02_56.dat
    15:
      - Brain_11_07_31_19_44_54.dat
    20:
      - Brain_11_07_31_20_27_33.dat
    25:
      - Brain_11_07_31_21_09_59.dat
    30:
      - Brain_11_07_31_21_52_43.dat

# pbsubmit information
# ---
pbsubmit:
  nodes: 1
  ppn: 8
  vmem: 25gb
  username: krish
  priority: p40


# Misc
# gstream_recon simultaneous # of channels
# 4 is max for 32GB of RAM
# ---
gstream_simchans: 4
}}}

stagTE_6e_200um.config:

{{{
# base config
recon_basename: stagTE_6e_200um

# Scan configuration
# ---
pirtk_path: /space/pingpong/1/users/twitzel/projects/pirtk
init_script: /space/pingpong/1/users/twitzel/projects/pirtk/mgh_environment/init_launchpad.csh


# Path information
# ---
root_dir_output: /autofs/cluster/exvivo/T2_bay5_200um/recon/stagTE_6e_200um
raw_files_path: /autofs/cluster/exvivo/T2_bay5_200um/raw/
header_file: /autofs/cluster/exvivo/T2_bay5_200um/headers/meas_MID55_stagTE_6e_200um_fa10_seg0of7_FID13780.hdr
noise_cov_file: /autofs/cluster/exvivo/T2_bay5_200um/recon/stagTE_6e_200um

# Data Parameters Information
# Note that maintaining indendation is important
# the indendation space (2 characters) is not important.
# just have to be consistent
# ---
data_parameters:
  NoOfChannels: 31
  IdxOfFirstChannel: 1
  NoOfEchoes: 6
  NoOfSegments: 8

# Runs information
# outer loops represents the runs
# inner loop has flip angles and the header: datafile corresponding to them
# if the data is split into segments, give the datfile of each segment
# in a new line preceded with a '-' character. and make sure it's indented.
# ---
runs:
  1:
    10:
      - Brain_11_07_29_17_54_58.dat
      - Brain_11_07_29_18_56_52.dat
      - Brain_11_07_29_20_00_58.dat
      - Brain_11_07_29_21_05_13.dat
      - Brain_11_07_29_22_07_50.dat
      - Brain_11_07_29_23_10_28.dat
      - Brain_11_07_30_00_13_32.dat
      - Brain_11_07_30_01_16_18.dat
    20:
      - Brain_11_07_30_02_19_25.dat
      - Brain_11_07_30_03_22_38.dat
      - Brain_11_07_30_04_25_34.dat
      - Brain_11_07_30_05_28_08.dat
      - Brain_11_07_30_06_31_30.dat
      - Brain_11_07_30_07_34_00.dat
      - Brain_11_07_30_08_37_14.dat
      - Brain_11_07_30_09_38_51.dat
    30:
      - Brain_11_07_30_10_41_09.dat
      - Brain_11_07_30_11_43_49.dat
      - Brain_11_07_30_12_47_06.dat
      - Brain_11_07_30_13_52_22.dat
      - Brain_11_07_30_14_53_55.dat
      - Brain_11_07_30_15_56_06.dat
      - Brain_11_07_30_16_59_18.dat
      - Brain_11_07_30_18_02_11.dat

# pbsubmit information
# ---
pbsubmit:
  nodes: 1
  ppn: 8
  vmem: 25gb
  username: krish
  priority: p30


# Misc
# gstream_recon simultaneous # of channels
# 4 is max for 32GB of RAM
# ---
gstream_simchans: 4
}}}

=== Running Commands ===

All commands will be run with the following format:

{{{
python $KPATH/recon.py <subcommand> <configuration file> <optional parameters>
}}}

subcommand: grestream_recon, dispconfig, convert_osnr_mgh, etc. 

configuration file: the name of the config. file. e.g. stagTE_6e_200um.config  

optional parameters: depend on the operation

 * Note: Most of the commands have --simulate option.  This means the actual commands are not run but the listing of all commands are shown so that the user is aware whats going to be run on launchpad 
 * Note: Most of the commands have --run option.  This selects the run number to process.  For example, run --2  selects the 2nd run.  Even if it isn't given, if a certain subprogram needs the run information, it will prompt the user.

==  Running exvivo_recon ==

=== dispconfig ===

Displays all the information parses from the configuration file.  In addition, has the details parsed from the header file too.  Doet not do anything but it is a sanity check it is advisable to run this the first thing after creating the config file: 

{{{
python $KPATH/recon.py dispconfig <configfile>
}}}

=== mkdirtree ===

Makes the directory tree under the root_dir_output.  Creates the hierarchical run*==> FA*==> echo* directories.  Also, writes a file stream-data.cfg for every flip angle, which is a required input for the actual reconstruction step.

{{{
python $KPATH/recon.py mkdirtree <configfile> <extra_options>
}}}

extra options:
 * --run <run_number>
 * --simulate 

=== grestream_recon ===

Generates files filled with recon commands which are supposed to be sourced in launchpad. This is the main reconstruction step. Run grestream_recon in directory where you want launchpad commands text file to be written. 

NOTE: grestream_recon launchpad commands may need to have vmem set to 50gb, or higher than 25gb. 

{{{
python $KPATH/recon.py grestream_recon <configfile> <extra_options>
}}}

extra options:

 * --run <run number>
 * --simulate 

'''Warning:''' The resulting files must be sourced only from launchpad.  The individual commands use pbsubmit and they work only in launchapd.

The pbsubmit command submits commands which follow the template 

{{{
grestream_recon --cfg <configfile> --simchans 4 --startchan 0 --startecho [echo to reconstruct] --output basename >& recon.log
}}}

This will create recon_c00_mag.bin and recon_c00_phas.bin files for all the channels c00 through c30. It will also create recon_RSS.bin


'''Note:''' It is a good idea to run with the --simulate option then copy the pbsubmit commands in groups of 2-4 into launchapd 

=== Optional steps (skip to optimal_combine step) ===

==== convert_rss_mgh ====

This step converts the recon_RSS.bin files generated by the previous step to .mgh indirectly i.e. this step outputs the MATLAB .m files needed for the conversion after which the user needs to cd to that directory and run the MATLAB scripts in a machine with big memory like icepuff1. In future, exvivo_recon will have the ability to convert the files without the intermediate MATLAB scripts.


{{{
python $KPATH/recon.py convert_rss_mgh <configfile> <extra_options>
}}}

extra options:
 * --run <run number>
 * --simulate 

The MATLAB filse are written in the run* directory  – $root_dir_output/run*. (see the configuration file format for more information)

==== robust_register_rss ====

This step creates the average of the recon_RSS.mgh and recon_RSS_sqrt.mgh (from the previous step). It also synthesizes the parameter maps for the RSS and the RSS_sqrt and puts them in the $root_dir_output/run*/parameter_maps_RSS and $root_dir_output/run*/parameter_maps_RSS_sqrt. Make sure you run it in a machine with a big enough memory like icepuff1. Also, need to source FreeSurfer environment first because this subprogram makes use of FreeSurfer commands.

{{{
python $KPATH/recon.py robust_register_rss <configfile> <--sqrt> <extra_optiosn>
}}}

=== optimal_combine ===

This optimally combines the individual channels’ reconned .bin files in each echo. It makes use of the noise covariance matrix of the scanner. This subprogram should be run only from launchpad since it makes use of pbsubmit. And once you login to launchpad, make sure to source the Python environmet. Activate NMR center Python

Information from the noise covariance .dat file needs to be converted to bin files using the matlab script write_incov_bin.m. Copy this matlab script to the headers directory for the case you are working on. 

{{{
/autofs/space/monster_003/users/krish/streaming/code/write_incov_bin.m
}}}

Replace the path on the line 4 which begins with "meas_noise =..." to point to the noise covariance .dat file for the case you are working on. Run the matlab script using the newest version of matlab by typing 'matlab.new' in the terminal. After running write_incov_bin.m in Matlab, it will create the incov_imag.bin and incov_real.bin files in the same directory. The .bin files should not be moved since the optimal combine python code always looks in this directory (../headers).

Since all the individual nodes in the cluster write to the same storage area, you might end up bottlenecking the I/O. So, to mitigate that this subprogram has options to send only a batch of commands to the cluster. You’ll run the subsequent batches once the previous batch is done. This is done by --howmany and --batchnumber options. For instance, if your optimal_combine step has 24 commands (number of flip angles * number of echoes ), and you choose to send 10 commands to the cluster everytime, you’ll invoke optimal_combine with:

 * --howmany 10 --batchnumber 1 (first batch of ten commands)
 * --howmany 10 --batchnumber 2 (second batch of ten commands)
 * --howmany 10 --batchnumber 3 (third batch of ten commands)

Note that the subprogram automatically send only 4 commands in the last btch, even though you specified 10.  The command is as follows:

{{{
python $KPATH/recon.py optimal_combine <configfile> --subjdir <path to parent dir containing headers subdir> <extra_options>
}}}

extra options:
 * --run <run number>
 * --simulate 
 * --howmany <how many commands>
 * --batchnumber <batch number> 

'''Note:''' IF you do not specify --howmany or --batchnumber the subprogram sends all commands, which is not advisable 

=== convert_osnr_mgh ===

This step converts the recon_osnr_cpp_mag.bin and recon_osnr_cpp_phas.bin files generated by the previous step to .mgh indirectly i.e. this step outputs the MATLAB .m files needed for the conversion after which the user needs to cd to that directory and run the MATLAB scripts in a machine with big memory like icepuff1. In future, exvivo_recon will have the ability to convert the files without the intermediate MATLAB scripts.

{{{
python $KPATH/recon.py convert_osnr_mgh <configfile> <extra_options>
}}}

extra options:
 * --run <run_number>
 * --simulate 

The MATLAB files are written in the run* directory  – $root_dir_output/run*. (see the configuration file format for more information)
