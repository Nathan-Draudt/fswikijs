#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Historical-Exvivo-Lowres-Recon.aspx
----
<<BR>>
<<BR>>

= Historical Exvivo Low Resolution Scan Recon Method =
'''Index''' <<TableOfContents>>
= Version 5: Method for data collected 2012 -2017 =

=== Average the Runs for Each Echo ===
Copy the avg.csh script from the main scripts directory to your flash dir:

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/avg.csh /<subjid_hemi_lowres>/mri/flash
}}}
Create mef*_echo*_avg.mgz files by running avg.csh in the flash dir. These averages will be used by the compute_optimal_combo.m script later. If you have only one run of each flip angle, you will need to add 'avg' to their file names so this script will find them or amend the script. (???)

 . '''Tip:''' This step can be done at the same time as you make parameter maps in the previous step.

=== Create Class Labels ===
Create air, gm, wm, and fluid labels on one of the parameter map volumes or any other volume that allows you to easily see those 4 distinctions. Save labels in the subjid_hemi_lowres/label dir (as gm.label, wm.label, fluid.label, air.label). If the scan was done in fomblin, the fluid label is not needed (however, you have to use different scripts ???).

 . '''Tip:''' The air and fluid labels can easily be done on any one of the single echoes or averages (???).

It is important to draw the labels on a volume that has ''not'' been rotated or conformed.

To do this in freeview, select "new ROI". Draw labels throughout the brain on different slices and in different planes. Some tips:

 * Change the windowing to make sure the air label doesn't cross the fluid barrier and same for fluid crossing into air.
 * Do not draw wm label over lesions or other wm pathology.
 * Be careful not to draw wm labels over subcortical gm.
 * Be sure to draw some labels at the borders. For example, with the gm label, you will want to draw a label near the border of the wm and near the border of the fluid.
 * The wm.label will also be used for intensity normalization so it is best to spread it out over space. Pick wm near very bright and very dark spots in the white matter. You want a wm label on voxels where there is a big bias field as this will be used to automatically create and apply a control.dat for normalization.

For an example of the amount needed and placement:

{{{
cd /autofs/space/tensor_020/users/hires/I26RH_recon/label/

freeview -v ../mri/parameter_maps/PD.mgz -l air.label -l gm.label -l wm.label -l fluid.label
}}}
Copy the compute_label_vals.csh script to your flash dir and run it there:

{{{
cp /cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/compute_label_vals.csh /<subjid_hemi_lowres>/mri/flash
}}}
This will create .dat files in the opt_files directory for each label you drew.

=== Compute Optimal Combo ===
Copy all the matlab scripts from the new_recon_scripts dir to the flash dir.

Load the PD.mgz and T1.mgz from the parameter_maps dir in freeview. Click around in the PD.mgz to see what value separates brain from non-brain. Change PD_thresh at the top of the compute_optimal_combo.m script, if necessary, so it is a value that brain is never below or in other words, the minimum value that is still brain and not non-brain. Choose a value for T1_thresh such that any voxels above that value are in non-brain in the T1.mgz. T1_thresh probably won't need to be changed case to case as much.

 . Some more advice for getting these values: PD_thresh: use box measure tool in FV, drag over entire region of brain, mostly interior looking for the *lowest* intensity value (excluding values of voxels in ventricles containing PLP).  Use the mouse to investigate the intensity of individual voxels in a specific region. T1_thresh: use box measure tool in FV, drag over perimeter of brain (cortical ribbon/midline) looking for the *highest* intensity value (excluding values of voxels in ventricles containing PLP). Use the mouse to investigate the intensity of individual voxels in a specific region.
 '''Tip:''' The above can be done at the same time as the "Create Labels" step.

Once PD_thresh and T1_thresh have been chosen, run the matlab scrips from the flash dir:

{{{
matlab.new < compute_optimal_combo.m
}}}
This will create the opt volume in the opt_files dir.

==== Removing Bright Voxels ====
This step is optional:

If the opt volume has bright voxels around the edge of the gm, you can remove these by running remove_bright_voxels.m from the flash dir.  This will create a corrected volume called opt_gw.masked.mgz to be used in later scripts.

{{{
matlab.new < remove_bright_voxels.m
}}}
Check the (masked) output against the original volume to make sure nothing was removed that shouldn't have been. If you decide to use the output from this script, rename opt_gw.mgz to opt_gw.unmasked.mgz and rename opt_gw.masked.mgz to opt_gw.mgz to avoid having to change the file name in the scripts.

To see an example of what the opt volume should look like, see: <<BR>> /cluster/exvivo/rock/4/users/hires/I26/I26RH_recon/mri/flash/opt_gw.conformed.mgz

To see an example of what the fluid_mask.mgz should look like, see: (what is this for???)<<BR>> /autofs/cluster/exvivo/sound/6/users/hires/I12/mri/flash/fluid_mask.mgz

== Choose Orig Volume ==
A volume with good wm/gm contrast must be chosen to make surfaces on. This volume is essentially taking the place of the MPRAGE used in invivo recons and will ultimately be called the orig.mgz.

 . The orig.mgz is usually registered to a high res scan in order to superimpose the high res label onto the low res surfaces.

For the orig.mgz, you want to choose a volume with even wm intensities and good gm/wm contrast. Consider the parameter map volumes (<subjid_hemi_recon>/mri/parameter_maps), the opt volume, as well as the mef{fa}_avg.mgz volumes in the mri dir in order to find a volume with even wm intensities and good wm and gm contrast.

 . '''Tip:''' Often the PD.mgz or opt volume are the top contenders in wm/gm contrast.

We also need a 2nd volume to threshold against the orig.mgz to get a wm segmentation. You may want to try out a few different volumes in the {{{kvlThresholdImage}}} tool to see which combination of volumes will give the best wm segmentation. You can skip to [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoRecons#SegmentWhiteMatter|those]] instructions but be sure to come back here to follow the steps on orienting and conforming the orig and any other volumes you are using in the threshold step. Then run the {{{kvlThresholdImage}}} tool on the conformed volumes and follow the rest of the Segment White Matter steps to get the ''conformed'' wm segmentation '''BEFORE''' making any edits to the wm. If you make surfaces with a non-conformed wm, you'll have to redo all of these steps.

When you have settled on the volume surfaces should be built on, make a copy called orig_noconf.mgz:

{{{
cp <volume choosing as orig> <subjid_hemi_recon>/mri/orig_noconf.mgz
}}}
Once the volume is chosen and copied to orig_nonconf.mgz, document what volume was used for the orig in the text document, NOTES.

== Orient the Volume ==
If you open the orig_noconf.mgz in freeview, you may see that the orientations of the brain (ie. coronal, sagittal, and horizontal) do not correspond to the orientation buttons in freeview. If this is the case, rotate the volume so it corresponds to the correct RAS coordinates.

Aside from being in the correct RAS orientation, you will also want to make sure the slicing isn't so oblique that it would prohibit a good registration with the high res volume or histology. You may need to consult with Jean to check on this.

 . '''Tip:''' Verify which hemisphere you are working with in the demographics spreadsheet so you can make sure you rotate it so the lateral side is in the correct location (right or left).

Save the oriented volume with _rot added to the end (i.e. orig_nonconf_rot.mgz) and be sure to save the transformation matrix (orig_nonconf_rot.mgz.lta) along with it.

== Copy RAS Coordinates to all Volumes & Conform ==
If orientation was necessary, we will have to copy the new orientation parameters to the other volumes using this script:

{{{
/cluster/exvivo/rock/4/users/hires/scripts/new_recon_scripts/orient.csh
}}}
Copy the script to the flash dir and run it from there after editing the subject name at the top of the script.

This script will concatenate the transformation matrix from the previous step with the transformation matrix necessary to conform the volume (to a 256x256x256 matrix). Doing this will allow us to avoid multiple interpolations. The concatenated transformation matrix will be applied to the orig_noconf.mgz and opt_gw.mgz. Final outputs will be in the mri dir and called orig.mgz and opt_gw.conformed.mgz.

If there are any other volumes that will also need to be rotated and conformed (i.e. to use for wm segmentation), orient & conform them using the commandline below as an example:

{{{
mri_convert -rt cubic -at orig_ras_conf.lta -ns 1   PD.mgz  PD.conformed.mgz
}}}
If orientation was not necessary, the volumes still must be conformed. This can probably be figured out from the scripts but add more instructions here (???).

== Segment White Matter ==
This  is the most difficult step and it can be very time consuming. You might  spend a lot of time trying out the different methods described below to  see what will work best with the scan you have. The various outputs  that come from these methods can be tweaked either by changing  thresholds within the method or by adding control points and changing  the intensity values in your scan. No segmentation will be perfect and  will likely require a lot of manual intervention (you will have to fill  in '''all''' the subcortical structures and will have to probably erase  many voxels surrounding the wm that are included in error). Do the best  you can to get the right balance of not too many incorrect voxels being  left in the segmentation and not too many correct voxels being left  out. All of these methods work well if the wm and gm are ''each''  uniform in intensity all throughout the brain and if wm and gm have  intensity values that are very different from each other throughout the  brain (which is why control points can help). Keep in mind that large  missing sections can be filled in easily by drawing a circle around it  and using the fill method.



== Edit WM Volume ==
When editing wm, save the edits as wm_edit.mgz.  To do this, open wm_init.mgz as shown below and make a few edits and save as wm_edit.mgz, from this step forward only make edits to wm_edit.mgz (wm_init.mgz is used as an intermediate step in case we ever need to go back and look at wm segmentation).  When you are done making edits copy wm_edit.mgz to wm.mgz which will be used to create surfaces.

{{{
freeview -v orig.mgz  wm_init.mgz:colormap=heatscale
}}}
'''Note''': Must change brush value to 255 when wm_init.mgz is highlighted in order to be able to add voxels to an overlay in freeview.

Fill in ventricles (look at orig volume to see the borders of these subcortical structures), accumbens, caudate, vessels, putamen, pallidum, thalamus, ventralDC, lesions, hypointensities, and basal ganglia. Connect the temporal lobe if necessary. Remove the cerebellum if there is any. Hippocampus, the ventricle above hippocampus, and amygdala should '''not''' be filled in (they are too much trouble and don't matter because they do not cause topological problems). For an example of what needs to be filled in, look at the in vivo example, bert. Check the different views (sagittal, coronal, transversal) to see where connections need to be made. Shift+Middle click will fill in anything that is within an enclosed circle. Erase any gm or extraneous voxels and anything being labeled as wm that is not wm.

== Create T1 & Norm Volumes ==
Add control points throughout the wm using the orig.mgz and the opt_gw.conformed.mgz as guides for adding them in areas where the wm is non-uniform. The orig.mgz may make it easier to see these spots of non-uniformity whereas the opt_gw.conformed.mgz can show you areas that need control points by its wm values (wm should be around 110). Do not put control points on voxels that have a value of 0 in opt_gw.conformed.mgz.   Use the above section on control points as a guide on where they should be placed.

Freeview or tkmedit may be used for this step, if using freeview make sure to select "Control points" NOT "Way points".  Also when reloading control points select "Control points" NOT "Way points".

Save the control points as control.dat in the '''flash''' directory.

To see an example of how many control points you need and good placement, look at: <<BR>>

{{{
fv /autofs/space/tensor_020/users/hires/I26RH_recon/mri/orig.mgz -c /autofs/space/tensor_020/users/hires/I26RH_recon/mri/flash/control.dat
}}}
=== Run orient.csh again ===
From the flash dir, run the orient.csh script again (or copy it over from the main scripts dir if you have not already done so). It will search for control points in flash dir and as long as they exist, it will skip the conform steps in the first part of the script.

To see an example of what opt_gw.conformed.norm.mgz should look like, see:

{{{
}}}
To see an example of what opt_gw.conformed.T1.mgz should look like, see:

{{{
}}}
=== Make a brain.mgz ===
Create a symbolic link between brain.mgz and orig.mgz if you have not already created a brain.mgz through the preprocess steps (which don't seem to be necessary with the newest method but may have been run previously on a case???).

{{{
ln -s orig.mgz brain.mgz
}}}
== Make Surfaces ==
Run this script to make surfaces:

{{{
cp /autofs/space/rock_004/users/hires/scripts/new_recon_scripts/exv_surf_bruce.csh  subjid_hemi_recon/scripts
subjid_hemi_recon/scripts/exv_surf_bruce.csh >>& exv_surf_bruce.log
}}}
It can be run from any directory but you must change the subject information at the top of the script to apply to your subject.  You may have to change the values after the  -max_csf and -max_gray_at_csf_border flags if the surfaces do not look right. You can choose the values by clicking around in the opt volume to see what they mostly tend to be. -max_csf is the highest value you find for csf. -max_gray_at_csf border is the highest value you find in gm voxels bordering csf.

The script includes the following commands:

{{{
**Fixes pathological configurations in the wm.mgz; output is wm_pretess.mgz:
mri_pretess $mdir/wm.mgz wm $mdir/orig.mgz $mdir/wm_pretess.mgz

*Output is filled.mgz. Change -findrhv to -findlhv if running this on a left hemisphere.
mri_fill -fillonly -findlhv $mdir/wm_pretess.mgz $mdir/filled.mgz

*Change to 127 if rh; 255 if lh
mri_tessellate $mdir/filled.mgz 255 $sdir/$h.orig
cp $sdir/$h.orig $sdir/$h.orig.nofix
mris_smooth $sdir/$h.orig $sdir/$h.smoothwm
*Inflates surface.
mris_inflate $sdir/$h.smoothwm $sdir/$h.inflated
cp $sdir/$h.inflated $sdir/$h.inflated.nofix
*Output is spherical surface, ?h.qsphere
mris_sphere -w 0 -inflate -in 200 -q $sdir/$h.inflated $sdir/$h.qsphere

*toplogy fixer
mris_fix_topology -mgz $subj $h

*counts number of errors you have after topology is fixed. Want it to be zero. Still goes on if not zero but Bruce may have problems later if it is not zero.
mris_euler_number $sdir/$h.orig

*Smoothes tessellation of surface. We run this again since mris_fix_topology has fixed the errors and corrected the surfaces
mris_smooth $sdir/$h.orig $sdir/$h.smoothwm

*we run this again after mris_fix_topology
mris_inflate $sdir/$h.smoothwm $sdir/$h.inflated

*Use either mris_make_surfaces or mris_exvivo_surfaces. Can only use mris_exvivo_surfaces if have mef5 and mef30. If don't have, use mris_make_surfaces.
#mris_make_surfaces -sdir $SUBJECTS_DIR -noaseg -noaparc -max_csf 25 -max_gray_at_csf_border 30 -T1 opt_gw.conformed.normalized $subj $h

mris_make_surfaces -intensity .1 -nspring 1 -sdir $SUBJECTS_DIR  -min_border_white 80 -noaseg -noaparc -T1 opt_gw.conformed.T1  -max_csf 10 -max_gray_at_csf_border 15  -min_gray_at_csf_border 10  $subj $h

*Creates ?h.sphere; registers surfaces to atlas; makes cortical parcellation and stats
recon-all -cortribbon -sphere -surfreg -cortparc -parcstats -subjid $subj -hemi $h -noaseg
}}}

----
'''Below are more detailed notes for the processing described above:'''<<BR>>
All scripts referenced below are located here:<<BR>>
/autofs/space/rock_004/users/hires/scripts/new_recon_scripts

Important notes about directory structure that the instructions below and scripts assume:<<BR>>
-labels are saved in the label dir<<BR>>
-scripts create the following dirs:<<BR>>
mri/parameter_maps<<BR>>
mri/flash/opt_files<<BR>>
-assumes orig.mgz in mri dir<<BR>>


Bruce's scripts create a volume optimized for wm and gm contrast. This volume may allow for a better wm segmentation as well as an improved reconstruction of the pial surface which up until now has been pretty terrible. 

-Make sure to keep track of the command lines you use so that if need be, you can retrace your steps to diagnose a problem <<BR>>
-Before using any script make sure to open it and read the comments and make sure nothing needs to be edited before running 

CREATE OPT VOLUME<<BR>>
1. Create mef*_echo*_avg.mgz files using avg.csh in flash dir. These will be used by the compute_optimal_combo.m script later.

2. Create the parameter maps using robust_register script (run from flash dir) 
~Time saver tip: this can be done at the same time as step #1.

3. Create air, gm, wm, and fluid labels on one of the parameter map volumes or any other volume that allows you to easily see those 4 
distinctions and save them in the subjid/label dir (as gm.label, wm.label, fluid.label, air.label). <<BR>>
IMPORTANT: make sure labels are drawn on a volume that is not rotated or conformed yet. 

In freeview, you can do this by adding a new ROI. Draw labels throughout the brain on different slices and in different planes. Change the windowing to make sure the air label doesn't cross the fluid barrier and same for fluid crossing into air. Do not draw wm label over lesions or other wm pathology. Be sure to draw some labels at the borders. For example, with the gm label, you will want to draw a label near the border of the wm and near the border of the fluid.

For an example of the amount needed and placement:<<BR>>
cd /autofs/space/tensor_020/users/hires/I26RH_recon/label/

and run: <<BR>>
freeview -v ../mri/parameter_maps/PD.mgz -l air.label -l gm.label -l wm.label -l fluid.label

~Time saver tip: you can at least easily get the air and fluid labels done with one of the single echoes or averages. 

4. In the flash dir, run compute_label_vals.csh to create the label .dat files in the opt_files dir the script will make

5. Copy all the matlab scripts from the new_recon_scripts dir to the flash dir.

Load the PD.mgz and T1.mgz in freeview.<<BR>>
Click around in the PD.mgz to see what value separates brain from non-brain. Change PD_thresh at the top of the compute_optimal_combo.m script, if necessary, so it is a value that brain is never below or in other words, the minimum value that is still brain and not non-brain. Choose a value for T1_thresh such that any voxels above that value are in non-brain in the T1.mgz. T1_thresh probably won't need to be changed case to case as much.<<BR>>
~Time saver tip: the above can be done at the same time as step #4 (although the below part of this step cannot)

potential addition (LV):<<BR>>
PD_thresh: use box measure tool in FV, drag over entire region of brain, mostly interior looking for the *lowest* intensity value (excluding values of voxels in ventricles containing PLP).  use the mouse to investigate the intensity of individual voxels in a specific region.<<BR>>
T1_thres: use box measure tool in FV, drag over perimeter of brain (cortical ribbon/midline) looking for the *highest* intensity value (excluding values of voxels in ventricles containing PLP). use the mouse to investigate the intensity of individual voxels in a specific region.

run from the flash dir:<<BR>>
matlab.new < compute_optimal_combo.m<<BR>>
to create the opt volume in the flash dir

6. If the opt volume has bright voxels around the edge of the gm, you must run remove_bright_voxels.m from the flash dir, this will create a corrected volume called opt_gw.masked.mgz to be used in later scripts. Check the masked output against the original to make sure nothing has been removed that shouldn't have been. If you use the output from this script, rename opt_gw.mgz opt_gw.unmasked.mgz and rename opt_gw.masked.mgz to opt_gw.mgz so you don't have to change this in the scripts.

To see an example of what the opt volume should look like, see:<<BR>>
/cluster/exvivo/rock/4/users/hires/I26/I26RH_recon/mri/flash/opt_gw.conformed.mgz

To see an example of what the fluid_mask.mgz should look like, see:<<BR>>
/autofs/cluster/exvivo/sound/6/users/hires/I12/mri/flash/fluid_mask.mgz

-------

If orig.mgz already exists and you are rerunning surfaces on a case that was processed with the old method of reconstructing surfaces, skip down to section below the squigglies. Otherwise if this is the first time you are reconning this case:

CHOOSE ORIG<<BR>>
7. A volume with good wm/gm contrast must be chosen to make surfaces on. This will ultimately be called the orig.mgz. We also need a 2nd volume to threshold against the orig.mgz to get a wm segmentation. See the "Choose Orig Volume" section of the ExvivoRecons wiki for directions on how to select these different volumes. (You may even choose the opt_gw.mgz to be the orig)<<BR>>
~Time saver tip: You don't have to wait for the opt volume to be created if one of the parameter maps has excellent wm/gm contrast.

Before we segment the wm or make the surfaces, we will have to orient and conform the chosen volumes. The next steps describe this process. **However, you want to be sure these are the volumes you will use in the end before going through the work below.  Test out several candidates using the segmentation tool (kvlThresholdImage and so on) to see which give the best segmentation. See the "Segment WM" section of the wiki and step #12 below for information about this process. 

IMPORTANT: Record the thresholds and volumes you used to do the segmentation in a text file called NOTES saved in the mri dir. Also save the kvlEMSegment command you ended up using here.

ORIENT & CONFORM<<BR>>
8. Once you have chosen which volume will serve as the orig, make a copy of it in the flash dir and call it orig_noconf.mgz. If necessary, use freeview to rotate the orig into RAS and save as orig_rot.mgz and be sure to save a transform matrix (orig_rot.mgz.lta) along with it.

9. run orient.csh from flash dir. This script will concatenate the transformation matrix so it will rotate and conform all at once and avoid multiple interpolations. It will apply this concatenated transformation matrix to the orig_noconf.mgz and opt_gw.mgz. Outputs will be in the mri dir and called orig.mgz and opt_gw.conformed.mgz.

10. Orient & conform other volumes being used to get wm segmentation using the commandline below as an example (if run from flash dir):<<BR>>
mri_convert -rt cubic -at orig_ras_conf.lta -ns 1   PD.mgz  ../PD.conformed.mgz

SEGMENT WM<<BR>>
11. Use Koen's tools to create a wm.mgz in the mri dir (see the "Segment WM" section of the wiki). Save NOTES text file with volumes and thresholds used as well as the kvlEMSegment command. Edit wm filling in subcortical structures, etc. 

To see an example of what the wm.mgz should look like, see:<<BR>>
/autofs/space/tensor_018/users/hires/I27_lh_lowres/mri/wm.mgz

--------

CREATE T1 & NORM VOLUMES<<BR>>
12. add control points throughout the wm using the orig.mgz and the opt_gw.conformed.mgz as guides for adding them in areas where the wm is non-uniform. The orig.mgz may make it easier to see these spots of non-uniformity whereas the opt_gw.conformed.mgz can show you areas that need control points by its wm values (wm should be around 110). Do not put control points on voxels that have a value of 0 in opt_gw.conformed.mgz.   Use the wiki's section on control points as a guide on where they should be placed. 

Freeview or tkmedit may be used for this step, if using freeview make sure to select "Control points" NOT "Way points".  Also when reloading control points select "Control points" NOT "Way points".

Save them as control.dat in the **flash dir** 

To see an example of how many control points you need and good placement, look at:<<BR>>
fv /autofs/space/tensor_020/users/hires/I26RH_recon/mri/orig.mgz -c /autofs/space/tensor_020/users/hires/I26RH_recon/mri/flash/control.dat

13. run orient.csh again (from the flash dir). It will search for control points in flash dir and as long as they exist, it will skip the conform steps done earlier.

To see an example of what opt_gw.conformed.norm.mgz should look like, see:

To see an example of what opt_gw.conformed.T1.mgz should look like, see:


13a. Create a symlink between brain.mgz and orig.mgz if you have not created a brain.mgz through the preprocess steps (which don't seem to be necessary with this new method but may have been run previously on a case). 

MAKE SURFACES<<BR>>
14. run new_recon_scripts/exv_surf_bruce.csh script to make surfaces. You may have to change the values after the  -max_csf and -max_gray_at_csf_border flags if the surfaces do not look right. You can choose the values by clicking around in the opt volume to see what they mostly tend to be. -max_csf is the highest value you find for csf. -max_gray_at_csf border is the highest value you find in gm voxels bordering csf.  Be sure to edit the subject ID and hemi type variables at the beginning of the script.

15. Check that orig (not white) and pial surface are following cortical boundaries.<<BR>>
To see a good example of surfaces in an exvivo case, see:




~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If orig.mgz already exists and you are rerunning surfaces on a case that was processed with the old method of reconstructing surfaces:

7. Make sure orig.mgz exists, is in RAS, is conformed to 256 x 256 x 256 and is in the mri dir. 

8. If a transformation matrix exists for the orig.mgz it will need to be concatenated with one that conforms the opt volume (see orient.csh for an example). If it doesn't exist, you may be able to create one by using robust_register and the orig.mgz as a target. If that's not possible, you can put the opt in RAS and see if it lines up with the orig.mgz. If that isn't the case, you may have to create a new orig and redo the wm segmentation. Follow naming conventions seen in orient.csh (maybe make another version of orient.csh that works for this scenario?)

9. If you do not have to redo the wm segmentation, check that the wm.mgz lines up with the orig.mgz, the opt volume, and is accurate. Correct any inaccuracies. 

10. Follow steps 12-15 above.


Cases Bruce processed that need their dirs cleaned up so they follow the instructions above:<<BR>>
I34, I12, I20


= Version 4: Method for data collected 2007-2012 =
''**Bruce developed new scripts for optimal volumes on exvivo low res recons which have primarily replaced these and can be found at'' ExvivoRecons. ''The instructions here are for historical purposes and if someone needs to use the old method for a particular instance.**''

Collect '''multi echo''' (8 echoes) FLASH 1mm isotropic data for flip angles of 30, 25, 20, 15, 10 and 5 degrees (1.5T bay2).

== Data Location ==
The recon directory is here:

{{{
/autofs/space/rock_004/users/hires/recons
}}}
All low res scans should be symlinked to the recon directory '''and''' the subject's dir in the main directory (rock/4).

== Transfer Dicoms from Bourget ==
Before  transferring the dicoms, create a directory for your subject's data in  one of the recon partitions that still has space (i.e.  /cluster/con/6/users/hires):

{{{
mksubjdirs  <subjid_hemi_recon> (this command makes all the relevant freesurfer directories i.e. mri, surf, etc.)
cd <subjid_hemi_recon>/mri
mkdir flash
}}}
Locate dicoms on BOURGET and copy them to the subject's recon directory.

{{{
findsession <name you used to register subject on scanner>
cd /autofs/space/rock_004/users/hires/recons/<subjid_hemi_recon>
cp -r <directory given by findsession> .
}}}
Rename the transferred dicom directory to 'dicom', for example:

{{{
mv TrioTim-18001-20071025-182700-785000  dicom
}}}
Create  a link between the directory you created and the recon directory. Also  create a link between the directory you created and the main directory  for this hemi that is in rock/4/users/hires.

{{{
cd /autofs/space/rock_004/users/hires/recons
ln -s /location/of/<subjid_hemi_recon> .
cd /autofs/space/rock_004/users/hires/<subjid_hemi>
ln -s /location/of/<subjid_hemi_recon> .
}}}
'''Note:'''  If this brain has never been scanned before, you will have to first  create a main subject directory for that brain that lists just the  subject ID and hemisphere (<subjid_hemi>) within  rock/4/users/hires. For example, /autofs/space/rock_004/users/hires/I34.  Within this main subject directory, directories for each scan session  done with this brain are linked.

== Unpack Dicoms ==
Login to '''seychelles''' or '''launchpad''' and source the dev environment of freesurfer.

From the dicom directory, unpack the data:

{{{
cd /location/of/<subjid_hemi_recon>/mri/dicom
pbsubmit -f -m <your username> -q captain -l nodes=1:opteron -c "unpacksdcmdir -scanonly scan.log -src . -targ ."
}}}
'''Note''': -q captain -l nodes=1:opteron is only used in seychelles; launchpad won't recognize those commands

== Convert Dicoms to mgz Files ==
After the dicoms are unpacked, we need to convert them to .mgz files.

Copy the convert_dicoms script from the scripts dir in the main directory to this subject's dicom directory ('''do not create directories or open files in seychelles; do this in a terminal window not logged into either of those'''):

{{{
cp /autofs/space/rock_004/users/hires/scripts/convert_lowresdicoms.csh  /location/of/<subjid_hemi_recon>/dicom
}}}
The script will look like this:

{{{
foreach e (0 1 2 3 4 5 6 7)
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000002-000001.dcm  ../mri/flash/mef30_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000003-000001.dcm  ../mri/flash/mef25_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000004-000001.dcm  ../mri/flash/mef20_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000005-000001.dcm  ../mri/flash/mef15_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000006-000001.dcm  ../mri/flash/mef10_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000007-000001.dcm  ../mri/flash/mef5_run1_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000008-000001.dcm  ../mri/flash/mef30_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000009-000001.dcm  ../mri/flash/mef25_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000010-000001.dcm  ../mri/flash/mef20_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000011-000001.dcm  ../mri/flash/mef15_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000012-000001.dcm  ../mri/flash/mef10_run2_echo${e}.mgz" ; sleep 40
  pbsubmit -q captain -l nodes=1:opteron -c "mri_convert -nth ${e} *-000013-000001.dcm  ../mri/flash/mef5_run2_echo${e}.mgz" ; sleep 40
end
}}}
Edit  the script to apply to this subject. Change the echo numbers [i.e. (0 1  2 3 4 5 6 7)]. You will know the echo #s from your scan protocol  (sometimes it is in the name of the scan). For the numbers in the  script, always start with 0 such as in the example above which was an 8  echo scan. Change the flip angles [i.e. the "30" in mef30] so you have a  list of flip angles used for each run. And add/delete a set of runs  [run1, run2, etc.] for the amount of runs you did (see scan.log). Then  run the script from your dicom directory in '''seychelles''' or '''launchpad'''.

{{{
./convert_lowresdicoms.csh
}}}
This will take awhile to submit the jobs.

== Average the Echoes for each Flip Angle ==
After all  dicoms have been converted to .mgz files, we will average all the echoes  for each flip angle. The echoes [i.e. mef5_run2_echo6.mgz] are now  located in your flash directory.

{{{
cd  ../mri/flash
}}}
In this dir you should see something like this for each flip angle (below is an example for flip angle 10):

{{{
mef10_run1_echo1.mgz     mef10_run2_echo1.mgz
mef10_run1_echo2.mgz     mef10_run2_echo2.mgz
mef10_run1_echo3.mgz     mef10_run2_echo3.mgz
mef10_run1_echo4.mgz     mef10_run2_echo4.mgz
mef10_run1_echo5.mgz     mef10_run2_echo5.mgz
mef10_run1_echo6.mgz     mef10_run2_echo6.mgz
mef10_run1_echo7.mgz     mef10_run2_echo7.mgz
}}}
'''''For multiple flip angle and low resolution data:'''''

If you scanned multiple flip angles at low resolution, you will want to copy the following script to your flash directory:

{{{
cp  /autofs/space/rock_004/users/hires/scripts/avg_runs_perFA.csh  /location/of/<subjid_hemi_recon>/mri/flash
}}}
The script looks like this:

{{{
foreach fa (5 10 15 20 25 30)
pbsubmit  -c "mri_average -noconform mef${fa}_run*_echo*.mgz  mef${fa}_avg.mgz"; sleep 100
end
}}}
Note: To compute the root mean square (rms) of the echoes rather than the average, add the flag -sqr

Run the script from your flash directory in '''seychelles''' or '''launchpad'''.

{{{
./avg_runs_perFA.csh
}}}
Note: You can use mri_info on each run to find out the flip angle, if needed.

This script will create output files in the flash directory that end with '_avg.mgz' for each flip angle (i.e. mef30_avg.mgz).

We  average the echoes within a run and the runs for each flip angle  (ranging from 5 to 30).  We do not average across flip angles. When we  change the orientation later, we are orienting only the average of each  flip angle.

Once  the averages have been made, you want to load each average freeview to  check for any problems (artifacts, bad contrast, phase runs that  shouldn't have been included). Any flip angle that has a problem could  be excluded. Flip Angles with good contrast between wm and gm with no  artifacts may be used to get the orig volume. It is also a good idea to  look at the individual runs and echoes of each flip angle and exclude  any of those if necessary.

{{{
freeview -v mef30_avg.mgz mef25_avg.mgz mef20_avg.mgz mef15_avg.mgz mef10_avg.mgz mef5_avg.mgz
}}}
Copy  the mef${fa}_avg.mgz files from the flash dir to the mri dir so they  can be used for making surfaces (we make copies because they will be  reoriented and conformed later on):

{{{
cd <subjid_hemi_recon>/mri/flash
cp  mef??_avg.mgz ../   {*Note: ?? is for 2 digits [30] and ? is for 5}
cp mef?_avg.mgz ../
}}}
== Make Parameter Map for Averaged Volumes ==
Make  parameter maps for the averaged volumes (uses averages to create T1 and  PD maps and aligns images) in the subjects' mri/flash dir in '''launchpad''':

'''Note:''' Alternatively, you can ssh into '''icepuff1''' to make parameter maps.

{{{
cd <subjid_hemi_recon>/mri
mkdir parameter_maps
cd flash
pbsubmit -c "mri_ms_fitparms mef*avg.mgz ../parameter_maps"
}}}
'''Note:  This command will not create a T2* volume which is required for Bruce's  scripts. We are still comparing Bruce's scripts to this original method  to see if it makes a difference. We will update this wiki with info on  how to run those scripts once that is done. In order to create a T2*,  you must call the echoes individually when submitting them to  mri_ms_fitparms.'''

This will create:

{{{
flash10.lta  flash15.mgz  flash25.lta  flash30.mgz  PD.mgz
flash10.mgz  flash20.lta  flash25.mgz  flash5.lta   sse.mgz
flash15.lta  flash20.mgz  flash30.lta  flash5.mgz   T1.mgz
}}}
Often  the PD.mgz has better wm/gm contrast than the mef scans and can be used  as the orig. (Note: to do mri_ms_fitparms without the motion correct  use -n 0 in your command which you should do if you used robust_register  on the individual echoes for motion correction). '''Tip:'''  It's a good idea to take a look at the sse.mgz and compare it to past  scans. It is a measure of the error in the fitting of the parameter maps  and you shouldn't be able to see much anatomical structure in it.

Change  the group permissions so others on the project have access to the data  (should do this also when done with all processing):

{{{
cd /autofs/space/rock_004/users/hires/recon
/usr/pubsw/bin/setgrp -c <group> <subjid_hemi_recon>
}}}
== Choose Orig Volume ==
The  orig.mgz is used to make surfaces and is registered to the hires in  order to superimpose the highres label onto the lowres surfaces. Please  read the below carefully.

For  the orig.mgz, you want to choose a volume with even wm intensities and  good gm/wm contrast. Look at the parameter map volumes  (<subjid_hemi_recon>/mri/parameter_maps) as well as the  mef{fa}_avg.mgz volumes in the mri dir to find a volume with even wm  intensities and good wm and gm contrast. You may want to try out a few  different volumes in the {{{kvlThresholdImage}}} tool to see which combination of volumes will give the best wm segmentation. You can skip to [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoRecons#SegmentWhiteMatter|those]]  instructions but be sure to come back here to follow the steps on  orienting and conforming the orig and any other volumes you are using in  the threshold step. Then run the {{{kvlThresholdImage}}} tool on the conformed volumes and follow the rest of the Segment White Matter steps to get the ''conformed'' wm segmentation '''BEFORE''' making any edits to the wm. If you make surfaces with a non-conformed wm, you'll have to redo all of these steps.

Once you have settled on a volume, make a copy called orig.mgz:

{{{
cp <volume choosing as orig> <subjid_hemi_recon>/mri/orig.mgz
}}}
Once the volume is chosen and copied to orig.mgz, document what volume was used for the orig.mgz in  the text document, NOTES

Niranjini  has this step in her notes but Bruce said we would never average across  the flips. This is here just for historical reasons: If you choose the  average volumes, average the flip angles (5 through 30) to make  orig.mgz.

{{{
pbsubmit -q captain -l nodes=1:opteron -c "mri_average -noconform mef5_avg.mgz  mef10_avg.mgz mef15_avg.mgz mef20_avg.mgz mef25_avg.mgz mef30_avg.mgz orig.mgz"
}}}
The tag -noconform must be used whenever working with the averages before they are oriented.

== Orient the Volume ==
If you open  the orig.mgz in tkmedit, you may see that the orientations of the brain  (ie. coronal, sagittal, and horizontal) do not correspond to the  orientation buttons in tkmedit. If this is the case, we need to change  these orientations so they correspond to the correct RAS coordinates.

Open the volume with orient_mri. '''Note''':  if you are making rotations that are less than 90 degree angles, do so  in freeview so the registration matrix is saved. If you want the orig to  match up to the MTL scan to make highres to lowres registration easier  in the future, it is best to do that rotation now before creating the  wm.mgz.  If you use Freeview, when you save the rotated volume, although  it appears to be cut off, it will not be cut off when you save it.  Updating it on the fly within Freeview is costly, so it was designed  this way to keep it fast.

{{{
orient_mri --volume orig.mgz
}}}
See the [[https://freesurfer.net/fswiki/orient_mri|orient_mri wiki page]] for directions on its use. Save the oriented volume with _ras added to the end (i.e. orig_ras.mgz).

Note:  Make sure you check which hemisphere you are looking at in the  demographics spreadsheet so you can make sure you rotate it so that hemi  is in the correct location (right or left).

== Copy RAS Coordinates to all Volumes ==
If orientation was necessary, we will have to copy the new orientation parameters to the other volumes using this script:

{{{
cp /autofs/space/rock_004/users/hires/scripts/copy_ras_params.csh  <subjid_hemi_recon>/mri
}}}
The script will look like this:

{{{
#Copies new RAS oriented orig to each FA volume and renames it blah_ras.mgz. And then conforms it to 256 256 256 matrix and renames them all blah_ras_conf.mgz
foreach fa (5 10 15 20 25 30)
mri_copy_params mef${fa}_avg.mgz orig_ras.mgz mef${fa}_avg_ras.mgz
mri_convert -c  mef${fa}_avg_ras.mgz  mef${fa}_avg_ras_conf.mgz
end

#No longer need the non-conformed oriented averages so remove them and rename the conformed ones blah_avg.mgz
rm mef??_avg_ras.mgz
rm mef?_avg_ras.mgz

foreach fa (5 10 15 20 25 30)
mv mef${fa}_avg_ras_conf.mgz mef${fa}_avg.mgz
end

#Conforms orig that was oriented into 256 256 256 matrix now that we are done copying it.
mri_convert -c  orig_ras.mgz  orig.mgz
mv orig_ras.mgz orig_ras_noconf.mgz
}}}
Edit  the script if necessary. This script will copy the new RAS oriented  orig information to each FA volume and then conform them and the orig to  256x256x256 matrix. Output will be orig.mgz and the orig_ras.mgz will  be renamed orig_ras_noconf.mgz to indicate it is the oriented but  nonconformed version.

{{{
./copy_ras_params.csh
}}}
If  you did not need to orient the orig.mgz in the earlier step, you do not  need to run the mri_copy_params steps in the script but you do need to  run the mri_convert steps. Change the script so it looks like this:

{{{
#Conforms mef scans to 256 256 256 matrix and renames them all blah_conf.mgz
foreach fa (5 10 15 20 25 30)
mri_convert -c  mef${fa}_avg.mgz  mef${fa}_avg_conf.mgz
end

#No longer need the non-conformed oriented averages so remove them and rename the conformed ones blah_avg.mgz
rm mef??_avg.mgz
rm mef?_avg.mgz

foreach fa (5 10 15 20 25 30)
mv mef${fa}_avg_conf.mgz mef${fa}_avg.mgz
end

#Conforms orig that was oriented into 256 256 256 matrix now that we are done copying it.
cp orig.mgz orig_noconf.mgz
mri_convert -c  orig_noconf.mgz  orig.mgz
}}}
== Segment White Matter ==
This  is  the most difficult step and it can be very time consuming. You might   spend a lot of time trying out the different methods described below to   see what will work best with the scan you have. The various outputs   that come from these methods can be tweaked either by changing   thresholds within the method or by adding control points and changing   the intensity values in your scan. No segmentation will be perfect and   will likely require a lot of manual intervention (you will have to fill   in '''all''' the subcortical structures and will have to  probably erase  many voxels surrounding the wm that are included in  error). Do the best  you can to get the right balance of not too many  incorrect voxels being  left in the segmentation and not too many  correct voxels being left  out. All of these methods work well if the wm  and gm are ''each''  uniform in intensity all throughout the brain  and if wm and gm have  intensity values that are very different from  each other throughout the  brain (which is why control points can help).  Keep in mind that large  missing sections can be filled in easily by  drawing a circle around it  and using the fill method.

=== Option #1 (Koen's Tools): ===
Koen  has  created a GUI to help you view the segmentation as you are creating  it.  It also allows you to use intensity information from several  different  scans to find a good gm/wm threshold. This is currently the  best  segmentation method we have although that does not mean it will be   perfect or that the other methods below might not work better on your   case.

 . '''Threshold Out Noise'''
  . The first step is to threshold out structures that are not of any   interest (air, plp, bag, etc.) and thus create a mask consisting of only   the tissue classes you want to segment. By loading multiple volumes,   you can interactively define threshold values on one volume and apply   the resulting mask on another volume.

Choose  the  volume(s) where plp, bag, and air are a different contrast from  brain.  It's okay if there is not a lot of contrast between wm and gm.  In the  past, flash30.mgz from parameter_maps has worked well. The  orig.mgz will  be used as the volume to create the mask from (to be used  for  segmentation later).  Once the volume is chosen, document which  volume was chosen as the threshold volume and which threshold values  were used in the text document, NOTES, especially since you will need to  redo this step with the conformed volumes if they hae not already been  conformed.

{{{
cd <subjid_hemi_recon>/mri
kvlThresholdImage  orig.mgz  /path/to/second_volume.mgz
}}}
Where it says '''Image to mask''', choose the orig volume. Where it says '''Image to threshold''', choose the other volume you loaded. Use the scroll bar to change the '''Lower threshold''' and '''Upper threshold''' until you see a purple overlay covering all the stuff that you do not want (you do not want to cover gm or wm).

 * Use the '''View''' section to choose whether you see all planes or just one.

 * You   can scroll through the slices using the scroll bars at the top right  of  the screen in order to see how much you are masking out on the other   slices.
 * Check where it says '''Show inverse mask''' to see the actual mask that will be created. This will show everything that you will keep for the segmentation step.

 * You can change the '''Overlay opacity'''   to see the volume underneath. The lower threshold is originally set to   the minimum intensity value in the image (0) and the upper threshold   defaults to the maximum intensity value. Whatever is covered by the   overlay will be set to an intensity value of zero in the masked image.

Pressing  the '''Mask image'''  button will write out a file called "*_masked.mgz" (in this  case  orig_masked.mgz). This file will be the one you want to segment  with in  the next step (kvlEMSegment). (You can also choose to press the '''Write mask''' button to get a mask.mgz volume of just the mask and not the volume with noise masked out.)

 . '''Segment WM'''
  . The second step is to actually segment the wm from the gm. This  will   classify tissues using an automatically estimated Gaussian mixture and   polynomial MR bias field model. You would use this command from the   directory where the masked volume is:

{{{
kvlEMSegment  orig_masked.mgz  numberOfGaussians  biasFieldOrder  downSamplingFactor
}}}
 * numberOfGaussians = number of tissue classes. (You can try 2 for wm and gm or 3 for wm, gm, and CSF/plp.)
 * biasFieldOrder   = a number between 4 and 8. (The higher the #, the higher the spatial   frequencies in MR inhomogeneities the method tries to compensate for.)
 * downSamplingFactor   a number between 1 and 4. (The higher the #, the less voxels the  method  uses to estimate the model parameters: this speeds up  computation time  but possible at a loss of segmentation accuracy. For  example, when set  to 4 this tells the algorithm to only consider every  4th voxel in the  x-, y-, and z-directions for calculating the model  parameters, speeding  the computations up by a factor of 4^3 = 64.)

The suggested values to start with are:

{{{
kvlEMSegment  orig_masked.mgz 2 4 4
}}}
**Every   case is different so it is worth playing around with the different   values above if you are unhappy with the segmentation (definitely try   using 3 different tissue classes and/or a down sampling factor of 1 to   see if it improves your segmentation).

 . '''View Segmentation Results'''
  . Results are written out as '''crispPosterior_classX.mgz''',   one for each class (with 0 being wm and 1 being gm). To see the result   of the automated segmentation overlaid on the original MR image, you  can  use Koen's viewer:

{{{
kvlViewImage  orig_masked.mgz  crispPosterior_class0.mgz
}}}
Or   if you have several wm segmentations you would like to view at the  same  time to see which is better, you can do this in freeview:

{{{
freeview -v orig.mgz  wm_file1.mgz:colormap=heatscale  wm_file2.mgz:colormap=jet
}}}
'''Note:'''Sometimes '''crispPosterior_classX.mgz'''  volumes can be reversed i.e. 0 might appear as gm and 1 as wm. Koen  says the reversing of the class assignments is not a problem in itself -  essentially the algorithm fits two bumps to the histogram and doesn't  know anything about what they really mean. As long as the segmentations  look usable, you can go ahead and use the wm segmentation. Let Koen know  if you notice anything strange with the segmentations.

If   you are not satisfied with the segmentation, you can tweak the   thresholds in the kvlThresholdImage step or try out different parameters   in the kvlEMSegment step. If you still do not feel you are getting a   good segmentation, try out some of the optional tips for improving it   described below in the '''Optional''' section. '''Note''':  It may be  worth running the pretess script below even if you are happy  with the  segmentation - it will probably add in some wm voxels and cut  down on  some editing.

When  you are happy with the  segmentation you have, rename  crispPosterior_class0.mgz to wm_init.mgz.  You can now move on to the  Editing WM Volume step.  (Consider erasing  all the files Koen's tools  create that aren't needed...)

(For additional white matter segmentation options see bottom of the wiki.)

=== Optional (to get better segmentation before editing) ===
'''If you can't get a good segmentation, try out some of the suggestions below.'''

=== Add Control Points ===
You want  the white matter to look uniform in intensity and for there to be good  white matter/grey matter contrast. If there are any areas that are not  uniform, open the orig volume in tkmedit and add control points  throughout white matter at least 1 voxel away from the border. These  will be saved as tmp/control.dat (make sure you have a tmp dir created  and if you are using freeview, it will save them in the dir you are in).  If you would like to use the wm.mgz (or wm_init.mgz) to see what areas  are left out of the segmentation and therefore may need control points,  be sure to load the wm.mgz as the aux volume and not the main volume if  using tkmedit (bug in tkmedit won't let you choose control points if in  main). Do not put control points in subcortical structures because the  intensity values in these structures are very different from wm and by  adding control points in them, you will also be raising the intensity  values of the nearby wm by a ratio of 110/values where you put the  control points making that wm not uniform with the rest of the wm.

After  control points are added, mri_normalize is run in the script below to  set the area surrounding your control points to 110. If there are any  areas not at this intensity value, those would be the voxels you would  want to add more control points to.

{{{
cp /autofs/space/rock_004/users/hires/scripts/preprocess.csh <subjid_hemi_recon>/scripts
}}}
The  script will normalize the volume using those control points and will  create a brain.mgz, T1.mgz and brain_mask.mgz. Here is what it looks  like:

{{{
set echo=1

cd ../mri
mkdir nu

mri_convert orig.mgz nu/nu0.mnc
cd nu
nu_correct -clobber nu0.mnc nu1.mnc
nu_correct -clobber nu1.mnc nu2.mnc
nu_correct -clobber nu2.mnc nu3.mnc
nu_correct -clobber nu3.mnc nu4.mnc
mri_convert nu4.mnc nu.mgz


cd ../

foreach s (1 2 3 4 5 6 7 8 9 10)
mri_normalize -sigma 10 -fonly ../tmp/control.dat ../mri/nu/nu.mgz ../mri/brain.mgz
#changed /mri/nu to /mri/nu.mgz#
cp ../mri/brain.mgz ../mri/T1.mgz
cp ../mri/brain.mgz ../mri/brain_mask.mgz

end
}}}
The script is written so as to be run from your scripts dir. cd into that directory and:

{{{
./preprocess.csh
}}}
After  this finishes, try doing one of the wm segmentation methods above this  time using the T1.mgz. Once you are satisfied with the segmentation,  move on to the Editing WM Volume step below.

*Tip:  The matlab segmentation script could be used to help you see what areas  of the wm may need control points (the areas not within the normal wm  range being segmented by the script).

=== Use mri_pretess ===
This script  can be used to fix pathological configurations from the wm.mgz (like wm  voxels touching only at the corner). mri_pretess is run later on while  making surfaces as well but this script might be worth running if you  are having trouble getting a good segmentation. It will not likely fill  in huge gaps but might fill in smaller ones. You can find the script  here:

{{{
/autofs/space/rock_004/users/hires/scripts/mri_pretess_loop.csh
}}}
This is what the script does (it assumes you are running it from the subject's scripts dir):

{{{
cd ../mri

set dir = `pwd`

#Makes back up of original wm by calling it "before pretess"
cp $dir/wm.mgz $dir/wm_before_pretess.mgz

#Uses pretess command from Bruce's directory
cd /autofs/homes/004/fischl/dev/mri_mc/

#For every iteration, adds voxels to areas where voxels are connected on a diagonal. Uses brain.mgz as reference and saves new wm output as wm_fixed. Then copies wm_fixed to wm.mgz
foreach x (1 2 3 4 5 6 7 8 9 10)

#wm.mgz is filledvol; brain.mgz is normvol; wm_fixed.mgz is output
mri_pretess $dir/wm.mgz wm $dir/brain.mgz $dir/wm_fixed.mgz

cp $dir/wm_fixed.mgz $dir/wm.mgz

end
}}}
If  you do not have a brain.mgz from running the normalization script  described above, you can make a copy of the orig.mgz and call it  brain.mgz. Also, it is looking for a wm.mgz so if you only have  wm_init.mgz, make sure to change the script or make a copy to wm.mgz.  You can see if this script improves your segmentation after your first  segmentation attempt or even after you've improved the segmentation by  adding control points.

== Edit WM Volume ==
When  editing wm, save the edits as wm_edit.mgz.  To do this, open wm_init.mgz  as shown below and make a few edits and save as wm_edit.mgz, from this  step forward only make edits to wm_edit.mgz (wm_init.mgz is used as an  intermediate step in case we ever need to go back and look at wm  segmentation).  When you are done making edits copy wm_edit.mgz to  wm.mgz which will be used to create surfaces.

{{{
tkmedit -f orig.mgz -aux wm_init.mgz
}}}
or

{{{
freeview -v orig.mgz  wm_init.mgz:colormap=heatscale
}}}
'''Note''': Must change brush value to 255 when wm_init.mgz is highlighted in order to be able to add voxels to an overlay in freeview.

Depending  on what segmentation script you used, edit the wm.mgz (seg.m script) or  wm_init_tmp.mgz (EM segmentation script) or wm_init.mgz (Koen's tools).  Fill in ventricles (look at orig volume to see the borders of these  subcortical structures), accumbens, caudate, vessels, putamen, pallidum,  thalamus, ventralDC, lesions, hypointensities, and basal ganglia.  Connect the temporal lobe if necessary. Remove the cerebellum if there  is any. Hippocampus, the ventricle above hippocampus, and amygdala  should '''not''' be filled in (they are too much trouble and  don't matter because they do not cause topological problems). For an  example of what needs to be filled in, look at the in vivo example,  bert. Check the different views (sagittal, coronal, transversal) to see  where connections need to be made. Shift+Middle click will fill in  anything that is within an enclosed circle. Erase any gm or extraneous  voxels and anything being labeled as wm that is not wm.

== Make Surfaces ==
Run this script to make surfaces:

{{{
cp /autofs/space/rock_004/users/hires/scripts/exv_surf_bruce.csh  subjid_hemi_recon/scripts
subjid_hemi_recon/scripts/exv_surf_bruce.csh >>& exv_surf_bruce.log
}}}
It can be run from any directory but you must change the subject information at the top of the script to apply to your subject. '''Important''':  The script requires the existence of brain.mgz. If you ran the  preprocess script (because you added control points), you will have a  brain.mgz.. Otherwise, link the brain.mgz to the orig.mgz:

{{{
ln -s orig.mgz brain.mgz
}}}
The script includes the following commands:

{{{
*Fixes pathological configurations in the wm.mgz; output is wm_pretess.mgz:
mri_pretess wm.mgz wm brain.mgz wm_pretess.mgz

*Output is filled.mgz. Change -findrhv to -findlhv if running this on a left hemisphere.
mri_fill -fillonly -findrhv wm_pretess.mgz filled.mgz

*Change to 127 if rh; 255 if lh
mri_tessellate filled.mgz 127 ?h.orig
cp ?h.orig ?h.orig.nofix
mris_smooth ?h.orig ?h.smoothwm

*Inflates surface.
mris_inflate ?h.smoothwm ?h.inflated
cp ?h.inflated ?h.inflated.nofix

*Output is spherical surface, ?h.qsphere
mris_sphere -w 0 -inflate -in 200 -q ?h.inflated ?h.qsphere

*
mris_fix_topology -mgz <subj> ?h

*Counts number of errors after topology is fixed. Want it to be zero. Still goes on if not zero but Bruce may have problems later if it is not zero.
mris_euler_number ?h.orig

*Smoothes tessellation of surface. We run this again since mris_fix_topology has fixed the errors and corrected the surfaces
mris_smooth ?h.orig ?h.smoothwm

*we run this again after mris_fix_topology
mris_inflate ?h.smoothwm ?h.inflated

**Use either mris_make_surfaces or mris_exvivo_surfaces. Can only use mris_exvivo_surfaces if have mef5 and mef30. If don't have, use mris_make_surfaces.
mris_make_surfaces -w 0 -mgz -noaparc -noaseg <subj> ?h
mris_exvivo_surfaces -mgz -W 0 -flash30 mef30_avg -flash5 mef5_avg <subj> ?h

*Creates ?h.sphere; registers surfaces to atlas; makes cortical parcellation and stats
recon-all -cortribbon -sphere -surfreg -cortparc -parcstats -subjid <subj> -hemi ?h -noaseg
}}}
For Historical Purposes:

{{{
/autofs/space/rock_004/users/hires/scripts/exv_surf_jini.csh
}}}
Niranjini  has a slightly different script for making surfaces. They are mostly  the same but Bruce's uses mri_pretess and uses different options for the  mri-fill command than Niranjini's uses. The one other difference is  that Bruce includes the -noaseg flag with recon-all which is necessary  otherwise it will fail when it attempts to make an aseg. I would suggest  using Bruce's script.

Differences:

{{{
*Use when scan whole brain, it takes midpoint coordinates from corpus callosum, pons, rh and lh to separate hemispheres (gives them different intensity levels). -C gives the Talairach coords of the seed for the corpus callosum. -P gives coords for pons. -lh coords of wm seed for lh. -rh coords for wm seed for rh.

mri_fill -C -1 -25 15 -P 0 -18 -24 -rh 24 -24 28 -lh -28 -17 35 wm.mgz filled.mgz
}}}


----

= Methods for data collected prior to 2007 =

= Version 3 (Koen's Old Method): =
This  is Koen's original tools to segment wm. This is here mostly for  historical purposes and probably does not need to be used over any of  the other methods. Koen's method is based on this script:

{{{
/homes/13/koen/EMtrialHIRES/ems_segment_hires.m
}}}
You  have chosen an orig volume with the best wm/gm contrast. You also need  to choose a volume with good CSF contrast (where CSF and other  background is the darkest) as a mask volume. Koen's script will segment  the orig volume after using a mask of white and gray matter obtained by  intensity thresholding the mask volume. In other words, the darkest  voxels in the mask volume will be removed from the orig volume leaving  just the gray matter and white matter. Whatever you choose as your mask  volume needs to be oriented and conformed to a 256x256x256 matrix. In  the parameter maps dir, if you were using flash30.mgz as the mask you  would do:

{{{
cp flash30.mgz ../flash30.mgz
mri_copy_params flash30.mgz orig_ras_noconf.mgz flash30_ras.mgz
mri_convert -c  flash30_ras.mgz  flash30_ras_conf.mgz
rm flash30_ras.mgz
mv flash30_ras_conf.mgz flash30.mgz
}}}
Run the segmentation script by typing 'matlab -nodesktop' in your terminal window. Then do:

{{{
addpath /autofs/space/rock_004/users/hires/scripts
addpath /path/to/subjid_hemi_recon/mri/
ems_segment_hires('/path/to/subjid_hemi_recon/mri/orig.mgz', 0.9, '/path/to/subjid_hemi_recon/mri/flash30.mgz')
}}}
The  first input volume should be the volume with the best gray/white matter  boundary, usually PD.mgz. The second input volume should be the mask  volume with the best CSF contrast. The number in between the two paths  in the command is the mask threshold and can range from 0-1 (0.7 is the  default) and can be changed to get the best segmentation. The higher the  number the more light voxels you will take away. You can always type  'ems_segment_hires' to get the help output.

In the parameter_maps directory, the white matter classification generated by the script is:

{{{
classification1.mgz
}}}
The gray matter classification is:

{{{
classification2.mgz
}}}
Make a copy of the white matter to put in the mri dir:

{{{
cp classification1.mgz ../wm.mgz
}}}
Then you will need to reorient the wm.mgz and conform it to a 256x256x256 matrix:

{{{
mri_copy_params wm.mgz orig_ras_noconf.mgz wm_ras.mgz
mri_convert -c  wm_ras.mgz  wm_ras_conf.mgz
rm wm_ras.mgz
cp wm_ras_conf.mgz wm_init.mgz
}}}
You can now move on to the Editing WM Volume step.


= Version 2 (Niranjini's Method): =
== Segment with Matlab ==
Niranjini  created a matlab script that allows you to enter a range of intensities  that you would like to call wm. The script is located here:

{{{
/autofs/space/rock_004/users/hires/scripts/seg.m
}}}
And does this:

{{{
[v,M,mr] = load_mgh('../mri/T1.mgz') ;
i = find(v < 125 & v > 100) ;
vnew = zeros(size(v)) ;
vnew(i) = v(i) ;
save_mgh(vnew, '../mri/wm_init.mgz', M, mr) ;
exit
}}}
This  script loads the T1.mgz and finds intensities that are most likely  white matter, in this case - that which is between 100 and 125. The  script takes any values outside this and creates a new matrix where  these values are now set to zero so the wm intensites are all that is  left and this is saved as wm.mgz. If you do not have a T1.mgz (created  from the normalization step described below with the preprocess.csh  script) give the orig.mgz as your input or you can create a T1 with the  preprocess.csh script (just remove "-fonly control.dat" from the  script). Before running the script, hover over wm and gm voxels in your  input volume to find out what value most wm voxels are and what value  most gm voxels are then adjust the threshold numbers in the script  accordingly (with the max value wm reaches always on the left side).  Niranjni has several other versions of this script in  /autofs/homes/010/jini/scripts which may also be useful.

To run do:

{{{
matlab < seg.m
}}}
View  the wm_init.mgz over the orig.mgz to see if you are satisfied with the  segmentation. You may need to change the intensity range you gave the  script several times to find the best combination. If you still do not  feel you are getting a good segmentation, try out some of the optional  tips for improving it described below in the '''Optional''' section. Once happy with the segmentation, you can move on to the Editing WM Volume step.

{{{
/autofs/space/rock_004/users/hires/scripts/exv_surf_jini.csh
}}}
Niranjini has a slightly different script for making surfaces. They are mostly the same but Bruce's uses mri_pretess and uses different options for the mri-fill command than Niranjini's uses. The one other difference is that Bruce includes the -noaseg flag with recon-all which is necessary otherwise it will fail when it attempts to make an aseg. I would suggest using Bruce's script.

Differences:

{{{
*Use when scan whole brain, it takes midpoint coordinates from corpus callosum, pons, rh and lh to separate hemispheres (gives them different intensity levels). -C gives the Talairach coords of the seed for the corpus callosum. -P gives coords for pons. -lh coords of wm seed for lh. -rh coords for wm seed for rh.

mri_fill -C -1 -25 15 -P 0 -18 -24 -rh 24 -24 28 -lh -28 -17 35 wm.mgz filled.mgz
}}}
Check and change the group permissions if necessary so others on the project have access to the data:

{{{
cd /autofs/space/rock_004/users/hires/recon
/usr/pubsw/bin/setgrp -c <group> <subjid_hemi_lowres>
}}}


= Version 1 (Xiao's Method): =
See ExVivo.
== Segment with mri_ms_EM ==
Xiao's  script works in a similar manner to Koen's tools however there is no  GUI. You can play around with the threshold values quite easily though  and you may find that it is easier to be conservative labeling wm with  this script.

Edit the script below so it refers to the hemi you are working on:

{{{
cp /autofs/space/rock_004/users/hires/scripts/run_EMseg_one.csh <subjid_hemi_recon>/scripts
cd scripts
}}}
The script looks like this:

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons

set s = I24_Rh_recon

set mdir = $SUBJECTS_DIR/$s/mri
set surfdir = $SUBJECTS_DIR/$s/surf

cd $mdir

#Run EM segmentation, output is a synthesized volume EM_combined.mgz
mri_ms_EM -T 200 -R 20 -M 4 -beta 0.1 -noconform $mdir/mef30_avg.mgz $mdir/mef5_avg.mgz $mdir/mef10_avg.mgz $mdir/mef15_avg.mgz $mdir/

#Threshold EM_combined to get initial WM segmentation and brain_mask
mri_extract_largest_CC -T 220 $mdir/EM_combined.mgz $mdir/wm_init_tmp.mgz

#Convert the volumes to COR format
mri_convert -c $mdir/wm_init_tmp.mgz $mdir/wm_init.mgz


echo Please Edit wm_init.mgz to remove cerebellum and correct errors
}}}
With  mri_ms_EM, the -T flag sets the background noise threshold so in the  above example, anything with an intensity of 200 or less will be  considered noise and not white matter. Hover over wm voxels in your  input volume to find what intensity values are less than wm and adjust  the threshold accordingly. (This same threshold should also be adjusted  for the second step, mri_extract_largest_CC). -R is the number of  iterations/rotations (10 is good as well although the example says 20).  -M is the number of classes which is set to 4 for exvivo since we have  1) white matter 2) grey matter 3) formalin/plp and 4) noise.

For  mri_extract_largest_CC, adjust the -T flag to a different threshold if  you are not satisfied with your initial segmentation (this step only  takes a minute or two to run). Note that this command is taking its  intensity values from the EM_combined.mgz volume that was created from  the mri_ms_EM step.

View the wm_init.mgz over the  orig.mgz to see if you are satisfied with the segmentation. If not,  play around with the thresholds in the script above. If you still do not  feel you are getting a good segmentation, try out some of the optional  tips for improving it described below in the '''Optional''' section.

If you have several brains to segment, you can run the above script on all of them using this script:

{{{
/autofs/space/rock_004/users/hires/scripts/run_EM_all.csh <subjid_hemi_recon>/scripts/run_EMseg_all.csh
}}}
Once happy with the segmentation, you can move on to the Editing WM Volume step.
