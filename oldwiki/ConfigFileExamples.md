#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Config-File-Example.aspx
----
<<BR>>
<<BR>>



= Configuration File =
To run the scripts necessary for the offline recon, a YAML (Yet Another Markup Language) formatted configuration file needs to be written for the recon.

== Sample Configuration Files ==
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
stagTE_3e_200um.config:

{{{
# base config
recon_basename: stagTE_3e_200u
# Scan configuration
# ---
pirtk_path: /space/pingpong/1/users/twitzel/projects/pirtk
init_script: /space/pingpong/1/users/twitzel/projects/pirtk/mgh_environment/init_launchpad.csh
# Path information
# ---
root_dir_output: /autofs/cluster/autopsy/T12_08-31-2012/Bay5_09212012_200um/recon_3e_sameTR_FA20/
raw_files_path: /autofs/cluster/autopsy/T12_08-31-2012/Bay5_09212012_200um/raw/T12_bay5_09212012/
header_file: /autofs/cluster/autopsy/T12_08-31-2012/Bay5_09212012_200um/headers/meas_MID752_T12___stagTE_3e_200um_FA10_seg0of7_TR50_FID4376.hdr
noise_cov_file: /autofs/cluster/autopsy/T12_08-31-2012/Bay5_09212012_200um/headers/meas_MID553_CoilCovariance_FID4177.dat
# Data Parameters Information
# Note that maintaining indendation is important
# the indendation space (2 characters) is not important.
# just have to be consistent
# ---
data_parameters:
  NoOfChannels: 31
  IdxOfFirstChannel: 1
  NoOfEchoes: 3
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
      - T12_200um_12_09_22_21_02_12.dat
      - T12_200um_12_09_23_03_11_18.dat
      - T12_200um_12_09_23_04_15_30.dat
      - T12_200um_12_09_23_05_19_07.dat
      - T12_200um_12_09_23_06_23_18.dat
      - T12_200um_12_09_23_07_26_55.dat
      - T12_200um_12_09_23_08_31_06.dat
      - T12_200um_12_09_23_09_34_42.dat
    20:
      - T12_200um_12_09_22_21_02_12.dat
      - T12_200um_12_09_23_03_11_18.dat
      - T12_200um_12_09_23_04_15_30.dat
      - T12_200um_12_09_23_05_19_07.dat
      - T12_200um_12_09_23_06_23_18.dat
      - T12_200um_12_09_23_07_26_55.dat
      - T12_200um_12_09_23_08_31_06.dat
      - T12_200um_12_09_23_09_34_42.dat
    30:
      - T12_200um_12_09_22_21_02_12.dat
      - T12_200um_12_09_23_03_11_18.dat
      - T12_200um_12_09_23_04_15_30.dat
      - T12_200um_12_09_23_05_19_07.dat
      - T12_200um_12_09_23_06_23_18.dat
      - T12_200um_12_09_23_07_26_55.dat
      - T12_200um_12_09_23_08_31_06.dat
      - T12_200um_12_09_23_09_34_42.dat
# pbsubmit information
# ---
pbsubmit:
  nodes: 1
  ppn: 4
  vmem: 40gb
  username: vinke
  priority: p30
# Misc
# gstream_recon simultaneous # of channels
# 4 is max for 32GB of RAM
# ---
gstream_simchans: 4
}}}
