#acl ExvivoGroup:admin,read,write,delete,revert
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Histology.aspx

----
<<BR>>
<<BR>>

This page contains information about the cases used to validate the HistoRegister procedures

The registrations are created at:

{{{
/autofs/cluster/exvivo/users/mreuter/validation/
}}}
<<TableOfContents(2)>>

----

== I20 (LH) ==
Testing registration of blockface <-> MRI (Fomblin, or if bad PLP), no histo yet
||Histo || ||
||Histo Label || ||
||Blockface ||{{{/autofs/cluster/exvivo/Blockface/I20_MTL_blockface}}} ||
||Blockface Notes ||{{{/autofs/cluster/exvivo/Blockface/I20_MTL_blockface/I20_Sectioning_Notes_090811.doc}}} ||
||MRI Fomblin ||{{{/autofs/cluster/con_008/users/hires/I20_mtl_fomblin/mri/flash/flash20_100um_avg.mgz}}} ||
||MRI PLP ||{{{/autofs/cluster/exvivo/I20_mtl_smallsol/mri/flash/flash20_100um_avg.mgz}}} ||
||MRI T1 ||{{{/autofs/cluster/exvivo/I20_mtl_smallsol/mri/parameter_maps/T1.mgz}}} ||
||MRI Label || ||


=== Notes ===
Blockface:

 * good correspondence with histo
 * very small block (much ice around), need to be cropped (mogrify)
 * replaced images 0055, 0070 and 0259 with neighbors, because of ice on surface
 * also replaced images 0187, 0243, 0244, 0272, 0284, 0285, 0298, 0304, 0316, 0317, 0318, 0334, 0342, 0346, 0367, 0442, 0447, 0448, 0453, 0505, 0517, 0529, and 0544 with neighbors due to ice on surface (11/3/11 KH)

MRI:

 * both Fomblin and PLP exist on small block
 * contains bubbles

Histo:

 * not available yet
 * lower numbers of histology/blockface are more anterior medial temporal lobe
 * left hemisphere means histology will be flipped relative to blockface/MR

Labels:

 * no labels yet

----

== I23 (LH) ==
Testing registration of blockface <-> MRI (Fomblin, or if bad PLP), no histo yet
||Histo || ||
||Histo Label || ||
||Blockface ||{{{/autofs/cluster/exvivo/Blockface/I23_MTL_blockface}}} ||
||Blockface Notes ||{{{/autofs/cluster/exvivo/Blockface/I20_MTL_blockface/I20_Sectioning_Notes_090811.doc}}} ||
||MRI Fomblin ||{{{/autofs/cluster/exvivo/I23_mtl_fomblin/mri/flash/flash20_100um_5runs_avg.mgz}}} ||
||MRI PLP ||{{{/autofs/cluster/exvivo/I23_mtl_smallsol/mri/flash/flash20_100um_avg.mgz}}} ||
||MRI T1 ||{{{/autofs/cluster/exvivo/I23_mtl_smallsol/mri/parameter_maps/T1.mgz}}} ||
||MRI Label || ||


MRI:

 * both Fomblin and PLP exist on small block
 * bubbles may be a problem on Fomblin scan

Histo:

 * not available yet
 * lower numbers of histology/blockface are more anterior medial temporal lobe
 * left hemisphere means histology will be flipped relative to blockface/MR

Labels:

 * no labels yet

----

== I26 (RH) ==
Registration not as nice as I29, only Amygdala label, no histo label yet

||Histo ||{{{/autofs/cluster/exvivo/Histo/I26_mtl_gallyas_invert}}} ||
||Histo Label || ||
||Blockface ||{{{/autofs/cluster/exvivo/Blockface/I26_MTL_blockface}}} ||
||Blockface Notes ||{{{/autofs/cluster/exvivo/Blockface/I26_MTL_blockface/Sectioning_notes_08262010.doc}}} ||
||MRI Target ||{{{/autofs/cluster/con_006/users/hires/I26_mtl_small_sol_fomblin/mri/flash/flash20_mtl_100um_avg.mgz}}} ||
||MRI Label || {{{/autofs/space/rock_004/users/hires/I26/I26_mtl_small_sol_fomblin/mri/flash/amygdala_zs_version2.mgz}}}  ||

=== Notes ===
Blockface:

 * Registration: rotate blockface -30 degrees to match MRI and histo
 * 2952 camera moved further away
 * 2958 ice - removed
 * 2964 ice - removed
 * 4191 bright - maybe duplicate? - removed

MRI:

 * rotate y 180 in freeview
 * mri_convert -at resulting_transform.lta
 * (freeview did not resample volume, but mri_convert does using the transform)

Histo:

 * lower numbers of histology/blockface are more anterior medial temporal lobe
 * right hemisphere means histology is correct (not flipped) relative to blockface/MR

Labels:

 * Amygdala labels on MRI
 * maybe Zeynep can do histo (on what stain???)

----

== I27 (LH) ==
Hippo lables on MRI (only PLP), difficult case (only half of the blockface available, PLP difficult foreground segmentation).
||Histo Orig ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/histo/mtl_licor/gallyas/I27_mtl_gallyas_invert}}} ||
||Histo to be labeled ||{{{/autofs/cluster/exvivo/users/mreuter/validation/I27/histo/splitVol.mgz}}} ||
||Histo Label (rotated) ||{{{/autofs/cluster/exvivo/users/mreuter/validation/I27/histo/label111811KN_invrot.mgz}}} ||
||Blockface ||{{{/autofs/cluster/exvivo/Blockface/I27_MTL_blockface/I27_Organized_Blockface}}} ||
||Blockface Notes ||{{{/autofs/cluster/exvivo/Blockface/I27_MTL_blockface/I27_Organized_Blockface/NOTES}}} ||
||MRI PLP (orig) ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/flash20_100um_avg.mgz}}} ||
||MRI T1 map (orig) ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/parameter_maps/T1.mgz}}} ||
||MRI Fomblin (not labeled) ||{{{/autofs/cluster/con_008/users/hires/I27_mtl_fomblin/mri/flash/autofs/cluster/con_008/users/hires/I27_mtl_fomblin/mri/flash/flash20_mtl_100um_avg3runs.m}}} ||
||MRI PLP (labeled) ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/flash20_100um_avg_rotated_KH102809.mgz}}} ||
||MRI Label on PLP ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/HP_01192010KN.mgz}}} ||
||LTA (PLP_labeled to PLP_orig) ||{{{/autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/flash20_100um_avg_rotated_KH102809_ROTATED_TO_ORIGINAL_kh.mgz.lta }}} ||


=== Notes ===
Histo:

 * slices were fliped upside down
 * also need to be rotated 30 degrees
 * lower numbers of histology/blockface are more anterior medial temporal lobe
 * left hemisphere means histology is flipped relative to blockface/MR

Blockface:

 * posterior half is fuzzy
 * I27_Organized_Blockface contains only good blockface
 * Blockface-Histo Correspondence Notes (10.4.11 KH)
  * !D17H7467.JPG - Slice 36  - First slice
  * !D17H8323.JPG - Slice 164 - This might be a better starting point for the hippocampus registration, as this is the anatomical beginning of hippocampus
  * !D17H8662.JPG - Slice 214 - This photo has been duplicated because the actual photo (!D17H8650) was covered with ice
  * !D17H8680.JPG - Double thick slice was taken around here, so I duplicated this photo
  * !D17H9187.JPG - Slice 294 - Last slice of good blockface

MRI:

 * rotate x 90
 * Label on PLP, requires T1 map for registration
 * therefore registration target will be PLP and T1 in original space (lta from label to orig exists)
 * manually removed mri/seg/ before 100 after 279 (outside blockface)
 * manual foreground/background labeling necessary on T1

Labels:

 * Hippocampus labels on MRI
 * Hippo lables on histo (Khoa)

----

== I29 (RH) ==
Good registration, hippo labels on MRI and Gallyas (Khoa), amygdala labels (Zeynep is doing the histo)
||Histo sudan ||{{{/autofs/cluster/exvivo/I29_RT_100um/histo/mtl_licor/sudan/I29_mtl_sudan_invert}}} ||
||Histo sudan to be labeled amygdala ||{{{/autofs/cluster/exvivo/users/mreuter/validation/I29/splitVol.mgz}}} ||
||Histo nissl to be labeled amygdala ||{{{/autofs/cluster/exvivo/users/mreuter/validation/I29-nissl/histo/splitVol.mgz}}} ||
||Histo Label (Zeynep) || {{{/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/histo/amygdala_zs_new.mgz}}} ||
||Histo gallyas (for Khoa's label) || {{{/autofs/cluster/exvivo/users/mreuter/validation/I29-gallyas/histo/splitVol_rot.mgz}}} ||
||Histo Label (Khoa) || {{{/autofs/cluster/exvivo/users/mreuter/validation/I29-gallyas/histo/label121311KN.mgz}}} ||
||Blockface ||{{{/autofs/cluster/exvivo/I29_RT_100um/blockface}}} ||
||Blockface Notes ||{{{/autofs/cluster/exvivo/I29_RT_100um/blockface/Sectioning_notes_08062010.doc}}} ||
||MRI Target ||{{{/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/flash20_mtl_100um_avg4runs_rotX150_zs.mgz}}} ||
||MRI Label (Khoa) ||{{{/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/HP011212KN.mgz}}} ||
||MRI Label (Dorit)|| {{{/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/I29_dk_version5_CORTICAL_COR.mgz}}} or {{{/autofs/cluster/exvivo/I29_RT_100um/mri/flash/I29_amygdala_dorit_version4.mgz}}}||


=== Notes ===
MRI:

 * rotate x 180 in freeview (now resampling works in freeview)

Histo:

 * lower numbers of histology/blockface are more anterior medial temporal lobe
 * right hemisphere means histology is correct (not flipped) relative to blockface/MR

Blockface:

 * microtome adjustment after slice 294 (switched to smaller spacer)

Labels:

 * Amygdala labels on MRI (need to be fixed/fine tuned by Zeynep)
 * Amygdala labels on histo and MRI were created by Zeynep
 * Hippo labels on histo and MRI were created by Khoa
