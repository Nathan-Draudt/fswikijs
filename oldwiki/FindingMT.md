#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/MT.aspx
----
<<BR>>
<<BR>>

= MT Related Projects =
== Summary ==
This project involves collecting ''in vivo'' and ''ex vivo'' data to locate MT.

= Ex vivo =
== Data Collection ==
Data is collected in Bay 5 at 7T.  Previous scans were collected using the small solenoid coil, large solenoid coil, Jean's coil, square coil and circle coil.  After performing coil comparison tests between the circle coil, square coil and large solenoid it was found that the circle coil had the best SNR for scanning MT blocks (these comparisons are located in /autofs/cluster/exvivo/MT_coil_test).

When loading an MT sample on the circle coil.  The posterior side (the smaller side) should be facing up and the superior side (flat cut side) should be facing where the plug is coming out of the coil.  In other words, the ROI (MT) should be closest to the coil and facing away from where the plug is coming out. Below is a diagram of what this should look like:

{{attachment:circle_coil.jpg}}


Currently flips 10, 20, 30 and 45 are being collected with 6 echoes at 150um.  When processing, the echoes will be separated and two parameter map directories will be created, one for odd echoes using all flips and one for even echoes using all flips.  Collect as many runs of each flip as time will allow (usually between 5-8 runs, with a goal of collecting 6).  Diffusion is no longer collected at 7T because the gradients on the 7T are not strong enough to generate strong diffusion weighting without going to such a long TE that there is no signal left.   

There have been artifacts in some of the MT scans that are believed to be caused by folding over the bag onto the sample, for future scans we are going to try to cut the bag smaller to see if this prevents the artifacts.

'''''Scan Time'''''

 * meflash 150um scans: 2 hours per run (recently we have been making the FOV smaller to cut down the scan time to about 1.5 hours per run)

=== Processing MT Data ===
Follow the steps in the ExvivoRecons wiki under ''High Resolution Scan'' ending with the step ''Unpack Dicoms''

Once the dicoms have been unpacked, copy the following script into your dicom directory
||cp /autofs/cluster/exvivo/rock/4/users/hires/scripts/convert_dicom_mef_KH.py /location/of/subjid/dicom ||
 * change the ''runs'' to correspond with your scan.log
 * change the ''dcmdir'' to correspond with your dicom location
 * run this script on your own machine
 * this will create another script, ''convert_dicom_mef_rename.csh''
 * the above script will convert the dicoms to .mgz and put them into a directory that you must create first
||cd /location/of/subjid (should be one dir above the dicom dir) ||
||mkdir -p mri/flash ||
 * the script can now be run on launchpad

Once the dicoms have been converted to mgz files, copy the robust_register_150um_all_flips.csh script from the scripts dir to the subject's flash directory
||cp /autofs/cluster/exvivo/rock/4/users/hires/scripts/robust_register_150um_all_flips.csh /location/of/subjid/mri/flash ||
Edit the script to apply to this subject.  There are a list of directions at the bottom of the script of what to change for each subject. Once the script has been changed to apply to this subject, you must run this script on "monster" or one of the "icepuffs" 

 * login to "monster" from your own machine
 * source the dev environment of freesurfer
 * run the script from the subject's flash directory

This script will separate even and odd echoes and create parameter maps using ''all flips''.  The reason for separating the echoes is because of distortion that causes the image to look blurry when combining all echoes to create parameter maps.


In order to find out specific information about a dicom you can use mri_probedicom:
||mri_probedicom --i <dicom_you_need_information_for>.dcm >> header.txt ||
This will create a text file called ''header.txt'' that will have information about the dicom you have chosen.

=== Next to be Scanned ===
||'''Case''' ||'''Complete Case''' ||'''Notes''' ||
||MT20_I26 || || this is blocked and packed ||
||I11 || ||block needs to be cut further and pictures need to be taken; the staining on this case is only fair so we would only want to scan it if we were desperate for a case ||


=== Next to be Sectioned ===
||'''Case''' ||'''Complete Case''' ||'''Data Collected''' ||'''Coil Used''' ||'''Notes''' ||

||MAT17_I12 || no invivo || 5 runs of 10, 20, 30, 45 @ 150um (2 runs have scale by volume selected instead of scaled by slice) || circle coil || ||
|| MT18_I32 || no invivo || 6 runs of 10, 20, 30, 45 @ 150um || circle coil || ||
|| MT19_I25 || no invivo || 6 runs of 10, 20, 30, 45 @ 150um || circle coil || '''hold off on sectioning until do post-upgrade scan''' ||

=== Next to be Stained ===
||'''Case''' ||'''Status''' ||'''Stains''' ||'''Complete Case''' ||'''Data Collected''' ||'''Coil Used''' ||
||MT15_FHS42 ||currently being mounted ||series of 3 (nissl, gallyas, wildcard) || ||5 runs of 10, 20, 30, 45 @ 150um ||circle coil ||
||MT12_FHS37 || ||series of 3 (nissl, gallyas, wildcard) ||no invivo ||7 runs of 10, 20, 30, 45 @ 150um ||circle coil, first scan since Boris fixed the coil ||
||MT14_I30 || ||series of 3 (nissl, gallyas, wildcard) ||no invivo ||6 runs of 10, 20, 30, 45 @ 150um ||circle coil ||

=== Next to be Digitized ===
||'''Case''' ||'''Status''' ||'''Stains''' ||'''Complete Case''' ||'''Data Collected''' ||'''Coil Used''' ||
||MT7_I29 ||some slides digitized ||series of 3 (nissl, gallyas, wildcard) ||no invivo ||7 runs of 10, 20, 30, 45 @ 150um; extra run of 10 and 20 ||circle coil ||
||MT13_FHS38 ||currently being mounted and stained ||series of 3 (nissl, gallyas, wildcard) ||complete case ||7 runs of 10, 20, 30, 45 @150um; ||circle coil ||


== Script for inverting and autoleveling slide images ==
Peter Sand wrote a python script that gathers digitized histology images from the Licor Odyssey into a single directory:

 . ~sand/transfer/gather.py

If you're running this script on your Linux machine, you'll have to copy it to whatever directory your digitized histology images are in.  For example:

 . cd /autofs/space/rainbow_008/users/hires/MT4_FHS/histo <<BR>> cp ~sand/transfer/gather.py .

Currently it's most streamlined to run these scripts on the Windows machine next to the Licor Odyssey from the external HD where all the histo images are  saved.  In that case, there's no need to copy the script to that directory, as it'll  already be there.  Then you can just run the following command, making sure to change the input (ie. MT4_nissl) and output (ie. MT4_nissl_invert) directories to correspond to your particular case.  You'll have to run this script twice to gather both the 700.TIF and 800.TIF images.

 . python gather.py MT4_nissl 800.TIF MT4_nissl_invert <<BR>>

To invert the files, use this command (in the directory with the gathered images):

 . cd MT4_nissl_invert <<BR>> mogrify -contrast-stretch 8%x2% -negate -depth 8 -format png *.TIF

Then you can delete all the .TIF files from that directory (or copy the .png files to a different directory), and transfer these files to the network

The constrast-stretch option requires a recent version of ImageMagick.  You will also need Python in order to use the gather script.

=== Digitizing Schedule ===
*The 15 minute gaps are for renaming the previously scanned files and setting up the new files

 * 8:45 - 10:45
 * 11:00 - 1:00
 * 1:15 - 3:15
 * 3:30 - 5:30
 * 5:45 - 7:45

6 slides scanned in every 2 hour session = 30 digitized slides a day

=== Cases Reported for p41 ===
The following cases were reported for the p41 progress report in April 2012:
 *MT1
 *MT2
 *MT3
 *MT4
 *MT5
 *MT6
 *MT7
 *MT8
 *MT9
 *MT10 (2 blocks)
 *MT11
 *MT12
 *MT13
 *MT14
 *MT15
 *MT16
 *MT17


In vivo MT data is located here [[InvivoMT]]


 
