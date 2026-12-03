#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Gadolinium-vs.-LFB.aspx
----
<<BR>>
<<BR>>

= Gado vs. LFB =
'''Index'''
<<TableOfContents>>
== Summary ==
This project's goal is to compare gadolinium and LFB (Luxol Fast Blue) as contrast agents for ex vivo imaging. G3 began soaking in gado on 3/18/08 and was first scanned in Bay 2 on 3/20/08. G11 began soaking in lfb on 3/25/08 and was first scanned in Bay 2 on 3/27/08. Each week, the hemis are packed at 2pm on Thursday (gado first, then lfb) and scanned in Bay 2. On the next day (Friday) at 4pm, the hemis are unpacked and put back into their respective soak.

== Data Collection ==
The scan protocol is under Investigators--->Fischl--->Hemispheres_gadovslfb:

Resolution was 1 mm isotropic. We collected four 2D spin echo scans of about 10 minutes each (TR = 6 s), with 88 contiguous (interleaved) slices, therefore we could get the whole brain.

== Data Location ==
/autofs/space/rock_004/users/hires/gado_vs_lfb

Data is on:

 * tensor/10
 * rainbow/2
 * rainbow/4

== Data Processing ==

== Transfer Dicoms from Bourget ==
Before transferring the dicoms, create a directory for your subject's data in one of the hires partitions that still has space and change group permissions so others on the project have access to the data:
{{{
mkdir <subjid_substance_###> (i.e. G3_gado_005)
}}}

Create a link between the directory you created and the main hires directory (if necessary):
{{{
cd /autofs/space/rock_004/users/hires/gado_vs_lfb/
ln -s <path/to/<subjid_substance_###> .
}}}


Use findsession to locate the dicoms on BOURGET and then copy it to the directory you created.
{{{
findsession <name you used to register subject on scanner>
cd /autofs/space/rock_004/users/hires/<subjid_substance_###>
cp -r <directory given by findsession> .
}}}

Once the data has finished copying, rename the folder created 'dicom'. For example:
{{{
mv TrioTim-18001-20071025-182700-785000 dicom
}}}

== Unpack Dicoms ==
Login to seychelles, source the dev environment of freesurfer and set your SUBJECTS_DIR to the directory you created.

From the dicom directory, unpack the data:
{{{
cd $SUBJECTS_DIR/dicom
pbsubmit -f -m <your username> -q captain -l nodes=1:opteron -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}

== Convert Dicoms to mgz Files ==
After the dicoms are unpacked, we need to convert them to .mgz files. The script used to do this will put the .mgz files in directories you need to create:
{{{
cd $SUBJECTS_DIR
mkdir flash
mkdir parameter_maps
mkdir se
}}}

Copy the convert_dicoms script from the scripts dir in the main directory to this subject's dicom directory:
{{{
cp /autofs/space/rock_004/users/hires/gado_vs_lfb/scripts/convert_dicoms.csh $SUBJECTS_DIR/dicom
}}}

The script will look like this:
{{{
foreach e (0 1 2 3 4 5 6 7 8 9 10 11)
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000003-000001.dcm  ../flash/mef40_echo${e}.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000004-000001.dcm  ../flash/mef30_echo${e}.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000005-000001.dcm  ../flash/mef20_echo${e}.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000006-000001.dcm  ../flash/mef10_echo${e}.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000007-000001.dcm  ../flash/mef5__echo${e}.mgz" ; sleep 40
end
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert *-000002-000001.dcm  ../se/se11.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert *-000008-000001.dcm  ../se/se61.mgz" ; sleep 40
  pbsubmit  -q captain -l nodes=1:opteron -c "mri_convert *-000009-000001.dcm  ../se/se28.mgz" ; sleep 40
  pbsubmit -f -m astevens -q captain -l nodes=1:opteron -c "mri_convert *-000010-000001.dcm  ../se/se44.mgz" ; sleep 40
}}}

Edit the script to apply to this subject. Change the run numbers (*-000002-000001.dcm) for each flip angle/spin echo. Change the username for the last one to your username (this way you know when the last job is completed). Then run the script from your dicom directory in seychelles.
{{{
./convert_lowresdicoms.csh
}}}

These jobs will take awhile to submit.

== Make Parameter Map ==
Change the group permissions so others on the project have access to the data:
{{{
cd ../$SUBJECTS_DIR
/usr/pubsw/bin/setgrp -c <group> <subjid_substance_###>
}}}

In seychelles:
{{{
cd <subjid_substance_###>/flash
pbsubmit -q captain -l nodes=1:opteron -c "mri_ms_fitparms mef*_echo*.mgz ../parameter_maps"
}}}

This will create:
{{{
PD.mgz   T1.mgz      vol0.lta  vol1.lta  vol2.lta  vol3.lta  vol4.lta
sse.mgz  T2star.mgz  vol0.mgz  vol1.mgz  vol2.mgz  vol3.mgz  vol4.mgz
}}}

== Make T2 ==
Exit seychelles. Use Matlab to fit a line to the log of the intensities across the four time points for each voxel. Output will be T2.mgz:
{{{
cd /autofs/space/rock_004/users/hires/gado_vs_lfb/bin
./T2fit ../<subjid_substance_###>/se/T2.mgz ../<subjid_substance_###>/se/*
}}}
