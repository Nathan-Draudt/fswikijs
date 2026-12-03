#format wiki
#language en
#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT ==
[[https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/Exvivo-Data-Processing.aspx]] <<BR>>
-----------

'''Index''' <<TableOfContents>>

= Overview =
The following processing guidelines describe the most current way to process exvivo data collected on Bay 3 and Bay 5. For guidelines on collecting exvivo data, see ExvivoDataCollection. For information on processing exvivo recons, see ExvivoRecons. For a comprehensive list of exvivo documentation and related projects, see ExvivoProjects.
 
When processing a new case, create a main subject directory which will contain the scan data. Please refer to the ExvivoDataCollection wiki for naming convention and directory structure rules.

= Data Location =
The main directory is located here:

{{{
/cluster/exvivo/rock/4/users/hires
}}}

All data should be symlinked to the main directory.
 *There may be instances where the main directory is full. For this reason please be sure to indicate where the data lives on its respective Trello Board and consult Allison or Leah.

EXC and LETBI cases live on nicc servers. Fischl hemi's/whole brains live on vault6 for now.

'''EXC brains:'''

{{{
/space/nicc/2/EXC
}}}
'''LETBI brains:'''

{{{
/space/nicc/2/LETBI
}}}
'''Fischl brains:''' 

{{{
/space/vault/21
}}}

 
= Bay 3 =
The processing guidelines below describe many of the same steps on the TraumaProject wiki.
 
== Transfer Dicoms ==
1. Create a directory for the Bay 3 (3T) data under the main subject directory:

{{{
mkdir </cluster/exvivo/rock/4/users/hires/subjectid>
}}}
 *If full, ask Allison or Leah where the data should live
2. Use findsession to locate the dicoms on BOURGET:

{{{
findsession <name you used to register subject on scanner>
}}}
3. Transfer the dicoms from BOURGET to the directory you created on the cluster '''(do not run on launchpad!)'''

{{{
cd </path/to/your/data>
rsync -aP <directory given by findsession> .
}}}
4. Once the data has finished copying, rename the folder created 'dicom'. For example:

{{{
mv TrioTim-18001-20071025-182700-785000 dicom
}}} 
== Unpack Dicoms ==
Login to launchpad and source the dev environment of FreeSurfer.

Unpack the data from the dicom directory.

{{{
cd  /path/to/your/data/dicom
pbsubmit -f -m <your username> -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}} 
== Convert Structurals to .mgz Files ==
Convert the dicoms of the structural scans into .mgz (Meflash, SWI and trufi scans) files.

To do so, copy over the convert_structural_dicoms_bay3 script from the main Edlow scripts dir and follow the instructions to edit it for your case.

{{{
cp /space/nicc/2/scripts/convert_structural_dicoms_bay3.csh /path/to/your/data/dicom/
}}}

 *You will likely be converting for...
 *1mm, 550um, and 750um meflash- 3rd dicom- autoscaled magnitude image
 *SWI- 1st and 4th dicoms- magnitude and SWI images (do NOT convert mip or phase- phase is the second dicom, mip is the third)
 *Trufi- 2nd dicom- autoscaled image
After opening and editing the script in a text editor, login to launchpad and source the dev environment of FreeSurfer.
From the dicom directory, run:

{{{
./convert_structural_dicoms_bay3.csh
}}} 
== Create Parameter Maps ==
Process each file type individually using the instructions below.
You may reference and modify the scripts located in:

{{{
/autofs/space/nicc/2/scripts
}}} 
=== Meflash 1mm ===
1. Check the .mgz files for motion (between FA's and echoes within single FA)

2. If everything looks ok, use the standard procedure to create parameter maps '''(on launchpad)''':

{{{
ssh launchpad
cd  /path/to/your/data/mri
mkdir -p parameter_maps/1mm/
cd flash/1mm
pbsubmit -c "mri_ms_fitparms *.mgz ../../parameter_maps/1mm"
}}}
3. Check the parameter maps and make a note of which has the best contrast.

4. Take screenshots of the parameter maps, following the instructions [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoDataCollection#Snapshots|here]]. Save them under ./snapshots/parameter_maps/1mm.
 
=== Meflash 550um ===
1. Check the .mgz files for motion (between FA's and echoes within single FA)

2. If everything looks ok, use the standard procedure to create parameter maps '''(on launchpad)''':

{{{
ssh launchpad
cd  /path/to/your/data/mri
mkdir -p parameter_maps/550um/
cd flash/550um
pbsubmit -c "mri_ms_fitparms *.mgz ../../parameter_maps/550um"
}}}
3. Check the parameter maps and make a note of which has the best contrast.

4. Take screenshots of the parameter maps, following the instructions [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoDataCollection#Snapshots|here]]. Save them under ./snapshots/parameter_maps/550um.
 
=== Meflash 750um ===
1. Check the .mgz files for motion (between FA's and echoes within single FA)

2. If everything looks ok, use the standard procedure to create parameter maps '''(on launchpad)''':

{{{
ssh launchpad
cd  /path/to/your/data/mri
mkdir -p parameter_maps/750um/
cd flash/750um
pbsubmit -c "mri_ms_fitparms *.mgz ../../parameter_maps/750um"
}}}
3. Check the parameter maps and make a note of which has the best contrast.

4. Take screenshots of the parameter maps, following the instructions [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoDataCollection#Snapshots|here]]. Save them under ./snapshots/parameter_maps/750um.
 
=== SWI 550um ===
1. Check the .mgz files.

2. Average swi and mag volumes across runs

{{{
/space/nicc/2/scripts/avg_ind_runs_swi.csh
}}}
3. as well as across echoes

{{{
/space/nicc/2/scripts/avg_echo_swi.csh
}}}
=== Trufi 550um ===
1. Check the .mgz files.

Then, use the script located here to process the trufis:

{{{
/space/nicc/2/scripts/combine_trufis_fractional_cycle.csh
}}}
Or you can manually run each of the steps below:

1. Combine all of the fractional cycle volumes using mri_concat.

{{{
mri_concat --i trufi_550um_*deg.mgz --o trufi_550um_all.mgz
}}}
2.  Compute root mean square of previously concatenated volume

{{{
mri_concat --i trufi_550um_all.mgz --rms  --o trufi_550um_all_rms.mgz
}}}
== Process Diffusion Data ==
Initial cases from Bay 3 were processed using Benner's method. As of December 2017, Bay 3 diffusion scans are being processed using the process_exvivo_diff_bay3.sh script. For directions on processing exvivo diffusion data, see ExvivoDiffusion (under Lilla's Instructions). Benner’s method can also be found here.

'''NOTE''': b-vecs and b-vals are typically kept consistent throughout I-brain cases. Use recently processed cases as reference when creating your files.  
 
For more information about diffusion outputs, see the trac-all wiki.
 
== Quality Check the Data ==
Determine if a case viewing should be held.
 
== Cleanup ==
1. Copy all of the scripts you used to process the data (converting, averaging, etc.) into the "scripts" directory. This just makes it easier for someone else to come in and have all of your scripts in the same place.

2. If you ran any tests/experimental methods on the data, make a "tests" directory inside wherever you are testing (flash/tests/, parameter_maps/tests/, etc.) and move the unused files/folders there. Make sure you document what each test was for and your opinion of the outcome in your NOTES.txt file.

3. Update your NOTES.txt file listing important points and explaining processing steps.
 
4. Add your scan to brains_scanned.xls and update scan summary.
 
 
= Bay 5 =
For information on processing 7T scans, please see ExvivoRecons.
