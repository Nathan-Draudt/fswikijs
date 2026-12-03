#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Config-File.aspx
----
<<BR>>
<<BR>>

'''Index''' <<TableOfContents>>

= ConfigFile =
To run the scripts necessary for the offline recon, a YAML (Yet Another Markup Language) formatted configuration file needs to be written.

== Base Configuration ==

The basename of the scan be processed. An example is stagTE_8e_500um. This is also used by many of the subprograms as a part of the names of the files they output.
{{{
recon_basename: stagTE_8e_500um
}}}

== PIRTK Config ==

The paths of where pirtk sources can be found. The init_script consists of a bunch of things to initiate the launchpad.
{{{
pirtk_path: /space/pingpong/1/users/twitzel/projects/pirtk
init_script: /space/pingpong/1/users/twitzel/projects/pirtk/mgh_environment/init_launchpad_mkl.csh
}}}

*Note: This tells exvivo_recon where grestream_recon, one of the programs used to reconstruct the raw data is available.

== Path Config ==

These are the different paths/files information which exvivo_recon needs

{{{
root_dir_output: /autofs/cluster/exvivo/T2_bay5_200um/recon/stagTE_8e_500um
raw_files_path: /autofs/cluster/exvivo/T2_bay5_200um/raw/
header_file: /autofs/cluster/exvivo/T2_bay5_200um/headers/meas_MID271_meflash_8e_500um_30deg_FID13996.hdr
noise_cov_file: /autofs/cluster/exvivo/T2_bay5_200um/headers/meas_MID43_noise_cov_FID13768.dat
}}}

root_dir_output: where the root of the recon-ed data. Underneath this directory, we have the tree structure of runs, FAs and echoes.

raw_files_path: where all the raw files are stored. For the time being, it is assumed that they are all in the same path. Otherwise, the program won’t run properly.

header_file: Header of the raw data from which things like Number of Partitions etc. are gleaned.

noise_cov_file: where the noise covariance file of the scanner is located. This is needed for the optimal combine step.

== Data Parameters ==

Some parameters of the raw data which are needed. If you were involved in the scanning, you should have a fair amount of idea about these.

{{{
data_parameters:
  NoOfChannels: 31
  IdxOfFirstChannel: 1
  NoOfEchoes: 6
  NoOfSegments: 8
}}}

*Note: as mentioned above, all the parameters are indented two spaces from the 'root' data_parameters

*Important: the indentation width is important when writing the configuration file.  The amount of indentation can be arbitrary.  However, similar items must be grouped at the same indentation level.

== Runs Information ==

These give meaning to the actual raw data files. They are hierarchial and grouped into the number of runs, each of which has a number of flip angles and every flip angle has araw file corresponding to it (or in some cases, a bunch of files corresponding to it).
For a 2-run, 3-flip angle (10, 20, 30) scan, this is how the runs information looks

{{{
runs:
  1:
    10:
      - Brain_11_07_30_19_33_20.dat
    20:
      - Brain_11_07_30_20_45_06.dat
    30:
      - Brain_11_07_30_22_13_00.dat
  2:
    10:
      - Brain_11_07_30_23_41_25.dat
    20:
      - Brain_11_07_31_01_09_51.dat
    30:
      - Brain_11_07_31_02_37_44.dat
}}}

if the data is split into segments, give the datfile of each segment in a new line preceded with a ‘-‘ character. For a single run, 3-flip angle scan but each scan broken into multiple files (segments):

{{{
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
}}}

The number of Flip Angles across runs and the number of files across Flip Angles of all runs have to be consistent. And as you can observe, this is both human readable and parsable by a computer because the indentation is consistent.

== pbsubmit Information ==

Various launchpad parameters are given here. A number of exvivo_recon sub-programs use launchpad and they take their options from the information spec-ed here.

{{{
pbsubmit:
  nodes: 1
  ppn: 8
  vmem: 25gb
  username: krish
  priority: p30
}}}

== grestream Information ==

Information about the number of simultaneous channels in the reconstruction program 

{{{
gstream_simchans: 4
}}}

*Note: seems 4 is max for 32GB of RAM.  
