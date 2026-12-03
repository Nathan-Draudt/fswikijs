#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Cerebellum-Project.aspx
----
<<BR>>
<<BR>>
<<BR>>

= Hui's cerebellums =

== Top Up processing ==

Most cerebellum scans are run with top-up protocols, where the tissue is imaged using alternating polarities. The produces sets of images distorted in opposite directions.

Because the ground truth lies somewhere in between the two distortions, we can run top-up corrections (created by Rob F) on the data to get cleaner images.

The work flow is: split data into individual echoes, crop the images so they can work with Rob's scripts, run the top-up corrections on each echo, then create parameter maps from the corrected echoes.


 1. Use findsession, rsync scans from Bourget to /autofs/space/sulc_001/users/exvivo/<create you case folder>/dicom/
 1. You can get all the below mentioned scripts and see examples of how set-up and results here: /autofs/space/sulc_001/users/exvivo/I46_cerebellum_bay5_071719/
 1. run dcmunpack in the dicom folder to create a scan.log
 1. copy the convert.sh script from the example folder, change each dcm to the matching one in the scan log, run the script
 1. copy mri/prep_data.sh to your case directory, run the script. This splits the echoes and puts each set in their own directories.
 1. For each flip angle in mri/b0corr/ copy run_topup.sh over from the example, don't run yet. Open the run_topup script.
 1. Change the directory set in D= to one corresponding to your case
 1. make sure the echo and flash lines are uncommented, and the mri_average commands are commented.
 1. Now you will figure out the crop dimensions, this script uses FSL to crop the volume, so you'll use fslview to get the right dimensions. Open up any of the echoes with fslview (fslview <volume name>).
 1. Find a crop volume that the whole tissue fits in, and where the length of each dimension is divisible by 16.
 1. adjust the echo command in run_topup.sh like the following: "echo "<start X> <x length> <start y> <y length> <start z> <z length>" > ${OUT}/cropbounds.txt"
 1. find the dimension of distortion as seen in this video https://www.youtube.com/watch?v=vS1HpWr-gPs&feature=youtu.be
 1. Input the dimension of distortion into the script like so: flashtopup.sh ${D}/imROpos_e0000 ${D}/imROneg_e0000 <DIMENSION HERE (1,2, OR 3 [x, y, or z])> topup-hires $readouttime ${OUT} ${D}/imROpos_e000[0-3].nii.gz > ${OUT}/log.txt
 1. make the above changes to each run_topup for each FA, run for each FA
 1. run run_topup.sh - this makes the top up corrected images!
 1. copy run_topup_combinepolarities.sh over, make the same changes to it as you did the last script, run (this takes a long time - not needed for case viewing!).
 1. copy over run_mri-fitparms-corrected.sh run_mri-fitparms-original.sh and run_mri-fitparms-combinepolarities.sh from the example /mri dir
 1. change the D= path in each fitparms script to match your sample dir, check that string in the OUTDIR variable is a folder in your /mri dir, if you don't have that the maps will finish and not get saved!
 1. to see a set of images that are useful for case viewing copy this into your mri dir and run it /autofs/space/sulc_001/users/exvivo/I53_cerebellum_bay5_02122020/mri/view.sh

== Various Documentation ==
 * Cerebellum packing notes: /autofs/space/monster_001/users/morgan/cerebellum_project/cerebellum-packing-notes.docx
 * Table of scans we’ve completed: /autofs/space/monster_001/users/morgan/cerebellum_scans.xlsx
 * MRI Scanning Instructions for Cerebellum: /autofs/space/monster_001/users/morgan/cerebellum_project/Instructions_for_Scanning_Van_der_Coil.docx
 * Outline for cerebellum scans: /autofs/space/monster_001/users/morgan/cerebellum_project/Cerebellum-Scan-Plan.docx
 * Manual segmentation protocol/notes: /autofs/cluster/octdata/users/morgan/Cerebellum-segmentation-protocol.docx
 * Demographics of scanned cerebellum: /autofs/space/monster_001/users/morgan/cerebellum_project/cerebellum_demographic.xlsx
 * Processing scans: /autofs/space/monster_001/users/morgan/cerebellum_project/cerebellum-processing-notes.odt
