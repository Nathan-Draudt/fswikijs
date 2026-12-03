#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''

<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Solenoid-Scans.aspx
----
<<BR>>
<<BR>>



'''Index''' <<TableOfContents>>

== Transfer Dicoms from Bourget ==
''(Takes hours sometimes depending on resolution, number of runs)''

Before transferring the dicoms, create a directory for your subject's data in one of the hires partitions that still has space:

{{{
mkdir -p <subjid_structure>/dicom <subjid_structure>/mri/flash <subjid_structure>/mri/parameter_maps
}}}
Create a link between the directory you created and the main hires directory (if necessary):

{{{
cd /autofs/space/rock_004/users/hires/<subjid>
ln -s <path/to/subjid_structure> .
}}}
'''Note:''' If this brain has never been scanned before, you will have to first create a main subject directory for that brain that lists the subject ID. For example, /autofs/space/rock_004/users/hires/I26. Within this main subject directory, a directory for each scan session is made.

Use findsession to locate the dicoms on BOURGET and then copy it to the directory you created.

{{{
findsession <name you used to register subject on scanner>

cp <path_to_the_data_on_BOURGET>/* /autofs/space/rock_004/users/hires/<subjid>/<subjid_structure>/dicom/
}}}
== Unpack Dicoms ==
''(Finishes fairly quickly)''

Login to launchpad, source the dev environment of freesurfer and set your SUBJECTS_DIR to the directory you created.

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/<subjid>/<subjid_structure>
}}}
From the dicom directory, unpack the data:

{{{
cd $SUBJECTS_DIR/dicom
pbsubmit -f -m <username> -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
== Convert Dicoms to mgz Files ==
''(Finishes fairly quickly)''

'''''For single echo data:'''''

After the dicoms are unpacked, we need to convert them to .mgz files. Copy the convert_sol script from the scripts dir in the main directory to this subject's dicom directory:

{{{
cp /autofs/space/rock_004/users/hires/scripts/convert_sol.csh $SUBJECTS_DIR/dicom
}}}
The script will look like this:

{{{
pbsubmit -c "mri_convert *-000018-000001.dcm ../mri/flash/flash10_run1_120um.mgz"
pbsubmit -c "mri_convert *-000019-000001.dcm ../mri/flash/flash20_run1_120um.mgz"
pbsubmit -c "mri_convert *-000020-000001.dcm ../mri/flash/flash30_run1_120um.mgz"
pbsubmit -c "mri_convert *-000021-000001.dcm ../mri/flash/flash10_run2_120um.mgz"
pbsubmit -c "mri_convert *-000022-000001.dcm ../mri/flash/flash20_run2_120um.mgz"
pbsubmit -c "mri_convert *-000023-000001.dcm ../mri/flash/flash30_run2_120um.mgz"
}}}
Edit the script to apply to this subject. Change the run numbers [i.e. 23 in *-000023-000001.dcm] and the resolution [i.e. 120um] as necessary. Also add more runs for each flip angle if necessary. Convert phase images if needed. Then run the script from your dicom directory in launchpad.

{{{
./convert_sol.csh
}}}
'''''For multiecho data:'''''

Copy the convert_mef_sol script from the scripts dir in the main directory to this subject's dicom directory:

{{{
cp /autofs/space/rock_004/users/hires/scripts/convert_mef_sol.csh /autofs/space/rock_004/users/hires/<subjid>/<subjid_structure>/dicom
}}}
The script will look like this:

{{{
foreach e (0 1 2 3 4 5 6)
  pbsubmit  -c "mri_convert -nth ${e} *-000017-000001.dcm  ../mri/flash/flash30_100um_run1_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000019-000001.dcm  ../mri/flash/flash20_100um_run1_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000021-000001.dcm  ../mri/flash/flash10_100um_run1_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000023-000001.dcm  ../mri/flash/flash30_100um_run2_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000025-000001.dcm  ../mri/flash/flash20_100um_run2_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000027-000001.dcm  ../mri/flash/flash10_100um_run2_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000029-000001.dcm  ../mri/flash/flash30_100um_run3_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000031-000001.dcm  ../mri/flash/flash20_100um_run3_echo${e}.mgz" ; sleep 40
  pbsubmit  -c "mri_convert -nth ${e} *-000033-000001.dcm  ../mri/flash/flash10_100um_run3_echo${e}.mgz" ; sleep 40
end
}}}
Edit the script to apply to this subject. Change the run numbers [i.e. 23 in *-000023-000001.dcm] and the resolution [i.e. 100um]. Also add more runs for each flip angle if necessary. Then run the script from your dicom directory in launchpad.

{{{
./convert_mef_sol.csh
}}}
'''''For multi TE data:'''''

The script to convert dicoms for multi TE data is the same as the one that's used for single echo data. Sequences for multiple TE data have been generated specifically for small solenoid scans as Jean wanted to generate T2star maps for the MTL scans and to accommodate the scans in one weeknight slot and because of memory restrictions, multiple TE sequences were created. Script will look a bit like this.

The script will look like this:

{{{
pbsubmit -c "mri_convert *-000018-000001.dcm ../mri/flash/flash10_te16_100um.mgz"
pbsubmit -c "mri_convert *-000019-000001.dcm ../mri/flash/flash20_te24_100um.mgz"
pbsubmit -c "mri_convert *-000020-000001.dcm ../mri/flash/flash30_te32_100um.mgz"
pbsubmit -c "mri_convert *-000021-000001.dcm ../mri/flash/flash10_te16_100um.mgz"
pbsubmit -c "mri_convert *-000022-000001.dcm ../mri/flash/flash20_te24_100um.mgz"
pbsubmit -c "mri_convert *-000023-000001.dcm ../mri/flash/flash30_te32_100um.mgz"
}}}
== Average the Runs ==
''(Takes hours sometimes depending on resolution, number of runs)''

After all dicoms have been converted to .mgz files, we will average all the runs. The runs are now located in your flash directory.

{{{
cd ../mri/flash
}}}
'''''For single echo, multiple flip angle data:'''''

Copy this script to your flash directory:

{{{
/autofs/space/rock_004/users/hires/scripts/avg_runs_sol.csh
}}}
The script will look like this:

{{{
foreach fa (10 20 30)
pbsubmit -f -m <username> -c "mri_motion_correct2 -o flash${fa}_120um_avg.mgz -wild flash${fa}_run*_120um.mgz"
end
}}}
Edit the script for the correct username and resolution and run it from your flash directory in launchpad.

{{{
./avg_runs_sol.csh
}}}
This will create an output file in the flash directory that ends with '_avg.mgz' for each flip angle.

'''''For multiecho, multiple flip angle data:'''''

Copy this script to your flash directory:

{{{
/autofs/space/rock_004/users/hires/scripts/avg_mef_runs_sol.csh
}}}
The script will look like this:

{{{
foreach fa (10 20 30)
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo0_avg.mgz -wild flash${fa}_100um_run*_echo0.mgz"
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo1_avg.mgz -wild flash${fa}_100um_run*_echo1.mgz"
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo2_avg.mgz -wild flash${fa}_100um_run*_echo2.mgz"
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo3_avg.mgz -wild flash${fa}_100um_run*_echo3.mgz"
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo4_avg.mgz -wild flash${fa}_100um_run*_echo4.mgz"
 pbsubmit -f -m astevens -c "mri_motion_correct2 -o flash${fa}_100um_echo5_avg.mgz -wild flash${fa}_100um_run*_echo5.mgz"
end
}}}
Edit the script for the correct username, echo numbers and resolution and run it from your flash directory in launchpad.

{{{
./avg_mef_runs_sol.csh
}}}
This will create an output file in the flash directory that ends with '_avg.mgz' for each flip angle/echo combination.

'''''For single flip angle data:'''''

{{{
pbsubmit -f -m <username> -c "mri_motion_correct2 -o flash20_120um_avg.mgz -wild flash20_run*_120um.mgz"
}}}
Edit for the correct username, flip angle and resolution and run from your flash directory in launchpad.

'''''For multiple TE data:'''''

{{{
foreach fa (10 20 30)
pbsubmit -f -m <username> -c "mri_average -noconform flash${fa}_te* mef${fa}_100um_avg.mgz"; sleep 60
end
}}}
Edit for the correct username and run from your flash directory in launchpad.

Sometimes the average images generated by the above mentioned scripts don't look right- ie. it looks like motion artifacts have been incorporated. In such a case, use the following script.

{{{
/autofs/space/rock_004/users/hires/scripts/concat_runs.csh
}}}
This has been used when motion was bad, but you can't get T2* if you use this. You can run parameter maps on concatenated runs, but the concatenated version averages the echoes. Since  you can't call the individual echoes, you don't get the extra  contrast that does the T2* fitting.

== Make Parameter Map for Averaged Volumes ==
'''''For single echo, multiple flip angle data:'''''

Run the script from the flash directory in launchpad.

{{{
cd flash
pbsubmit -c "mri_ms_fitparms flash*_120um_avg.mgz ../parameter_maps"
}}}
'''''For multiecho, multiple flip angle data:'''''

{{{
cd flash
pbsubmit -c "mri_ms_fitparms flash*_100um_echo*_avg.mgz ../parameter_maps"
}}}
'''''For single flip angle data:'''''

Cannot do this step for single flip angle data.

Running this command uses all the data (multiple echoes, multiple flips, etc.) to estimate the best fit for the synthesized PD and T1 maps (multiecho data will also output a T2* map). Output may look something like this:

{{{
flash10.lta  flash20.lta  flash30.lta  PD.mgz   T1.mgz
flash10.mgz  flash20.mgz  flash30.mgz  sse.mgz
}}}
'''''For multiple TE data:'''''

Run the script from the flash directory in launchpad.

{{{
cd flash
pbsubmit -c "mri_ms_fitparms *avg.mgz ../parameter_maps"
}}}
This generates the T2star map.

'''Tip:''' It's a good idea to take a look at the sse.mgz and compare it to past scans. It is a measure of the error in the fitting of the parameter maps and you hsouldn't be able to see much anatomical structure in it. The .lta files are the motion correction transform.
