#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Inferring-Architechtonics.aspx
----
<<BR>>
<<BR>>

'''Index''' <<TableOfContents>>

All relevant scripts can be found here:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts
}}}

To download labels point outside users to this page: PerirhinalLabels

= Background about EC and PC Labels =
== Average Labels ==
Average labels were created through labeling of several subjects.  To determine which subjects were used to create the average labels:

{{{
 cd /autofs/cluster/exvivo/rock/4/users/hires/recons/scripts <<BR>>
 source subjects.csh

 echo $EC_RH_SUBJECTS
 echo $EC_LH_SUBJECTS
 echo $PC_RH_SUBJECTS
 echo $PC_LH_SUBJECTS
}}}
*The above commands show (as of 10/24/2012):

 . <<BR>>  EC_RH_SUBJECTS - I22_RH I_ellen, I10_ras_recon, I11, I16, G4_ras_recon, I24_Rh_recon I26RH_recon <<BR>>EC_LH_SUBJECTS - I7_ras_recon, I9_recon, I14, I15, G1, I20_lh_recon, I21_lh_recon, I23_LH, I25_lh_recon <<BR>>PC_RH_SUBJECTS - I10_ras_recon, I11, I22_RH, I24_Rh_recon, I26RH_recon, I34_rh_lowres_wiki, I29_recon_conformed  <<BR>>PC_LH_SUBJECTS - I9_recon, I20_lh_recon, I21_lh_recon, I23_LH, I25_lh_recon, FHS22_lowres, I27_lh_lowres

PC and EC average label are located:

{{{
/space/rock/4/users/hires/recons/fsaverage/label/?h.perirhinal.label
/space/rock/4/users/hires/recons/fsaverage/label/?h.entorhinal.label
}}}
*Note: I25_lh_recon was used to make the perirhinal label. I25_lh_lowres_rescan is the better exvivo recon when it comes to surfaces but the pc label is only on I25_lh_recon so both are symlinked to the recons dir.

These average labels were made by running these scripts:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/make_average_EC_label.csh
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/make_pc_average.csh (is this actually the correct script?)
}}}
The most recent snapshots of the average pc and ec labels are located here (as of 10/24/2012):

{{{
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/EC_tif
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/PC_tif_032112
}}}
These snapshots were made by using these scripts:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_avg_snapshots.csh - calls on ec_avg_label_snap to take pictures of every orientation of each inflated brain with the average label in tksurfer (saves these snapshots to the subjects label directory (?)
 /autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_avg_label_snap.tcl

/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_inf_snapshots.csh - calls on ec_inf_snap.tcl to take a picture of the inflated surface of the average brains in tksurfer with the ec label loaded
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_inf_snap.tcl

/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_medial_snapshots.csh - (??)

/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_reg_snapshots.csh - calls on ec_reg_snap.tcl to take a picture of the inflated surface of .....
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_reg_snap.tcl

/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_snapshots.csh (???)
/autofs/cluster/exvivo/rock/4/users/hires/recons/scripts/ec_label_snap.tcl
}}}
*make sure to change EC to PC to get the appropriate snapshots when getting snapshots for PC

To view the average labels on the surface, set the SUBJECTS_DIR to /autofs/cluster/exvivo/rock/4/users/hires/recons:

{{{
tksurfer fsaverage ?h inflated

File > Label > Load Label
Select ?h.perirhinal.label or ?h.entorhinal.label and hit okay
Tools > Labels > Copy Label Statistics to Overlay and hit okay
View > Configure > Overlay and Select Truncate under Display Options; Change the Min to 0.0001 and hit return and then change the Max to 1, hit return and now hit Apply
File > Curvature > Load Curvature > ?h.avg_curv  in order to get the curvature in the background. To get the grayscale: View > Configure > Curvature Display and then select Binary gray and hit Apply
}}}

== EC and PC Projects ==
Documentation about labels:

{{{
/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/ec_project
/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/pc_project
}}}
The labels created are here:

{{{
/autofs/space/rock_004/users/hires/recons/<subjid_hemi_recon>/label/
}}}
*Location of oriented I22 because original location had no space: /autofs/space/tensor_020/users/hires/I22_oriented

The naming convention for the labels is:

{{{
EC:
?h.lowres_area28_newv2.label (for scuba)
?h.lowres_area28_surf_newv2.label (for tksurfer)
PC:
(how are these labeled cant find that anywhere ?h.lowres_area35...?)
}}}

= Make and Edit Labels =
== Making Labels ==
If you need to make a label of ec or pc (or any other ROI), make a directory (outside of the mri dir.) to save the labels in and follow these directions:

{{{
cd /location/of/subjid_hemi_structure
mkdir label
cd mri/flash
}}}
Open the volume in freeview:

{{{
freeview -v flash_MT_150um_avg.mgz
}}}
Have Jean look at the ROI and advise on how far anterior it starts and how far posterior it ends.  Create a new volume in freeview and chance it to heatscale so you can see the anatomy underneath.  You want to use a fairly large brush to cover most of ec although it is not necessary to cover all of it. Do not get into the white matter.  If it is ec, save the label as ?h.highres_area28.mgz.  If is is pc, save the label as ?h.highres_area35.mgz

(add pictures about what a good ec and pc label should look like?)

== Map Label from High Res Volume onto Low Res Volume/Surface ==
=== Newer Method of Mapping ===
Copy the hires label to the lowres label directory for your particular subject, hemi, and ROI (i.e. are28 for EC or area 35 for PC):

{{{
cp <subjid_hemi_structure>/label/?h.highres_area??.mgz  <subjid_hemi_recon>/label
}}}
Copy the map_one_<roi>.csh and map_label_to_surf.tcl script to your subject's script directory:

{{{
cd <subjid_hemi_recon>/scripts
cp /autofs/space/rock_004/users/hires/scripts/map_one_roi.csh .
cp /autofs/space/rock_004/users/hires/scripts/map_label_to_surf.tcl .
}}}
The map_one_roi.csh script looks like this:

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons

set s = I29_rh_recon
set hemi = rh
set area = area35
set label_id = 222

cd $SUBJECTS_DIR/$s/mri/transforms
echo $s > id.dat
cat $SUBJECTS_DIR/scripts/id.dat >> id.dat

mri_vol2vol --xfm ${hemi}.highres_${area}.xfm --mov ../../label/${hemi}.highres_${area}.mgz --targ ../orig.mgz --interp nearest --o ${hemi}.highres_${area}_labelvol_lowres.mgz

mri_vol2surf --srcreg id.dat --src ${hemi}.highres_${area}_labelvol_lowres.mgz --hemi $hemi --surf orig --out ../../label/${hemi}.lowres_${area}.mgz --trgsubject $s

mri_vol2label --i ${hemi}.highres_${area}_labelvol_lowres.mgz --id ${label_id} --l ../../label/$hemi.${area}.label

cd $SUBJECTS_DIR/$s/scripts

tksurfer -white orig $s ${hemi} inflated -tcl map_label_to_surf.tcl
}}}
Edit the top of the script for the correct subject, hemi, ROI, and label ID.  The label ID is the numerical value of the FreeSurferLUT Color from the LookupTable in Freeview that you used to label the highres image.  You will also need to edit the ROI in the map_label_to_surf.tcl script to make sure the input and output specifices the correctly named files.

*Make sure your subject is symlinked to /autofs/space/rock_004/users/hires/recons otherwise you will experience errors.

The script takes the highres label volume you created and maps it to the lowres volume (orig.mgz) using the transform you saved when you registered the highres volume to the lowres volume (i.e. ?h.highres_area??.xfm). (See the ExvivoRecons wiki page) for directions on registering the two volumes.)  The mapped volume is called ?h.highres_area??_labelvol_lowres.mgz and is saved in the mri/transforms dir.  It then takes this volume and created a label (?h.area??.label) that gets mapped to the surface using the map_label_to_surf.tcl script.  The final output is a label mapped into surface space (?h.lowres_area??_surf.label), which the script will open for you on the inflated surface in tksurfer.

When mapping the highres label volume to the lowres volume, there might be some sampling artifacts and the label might need some edits (maybe not all datasets, but some might). In order to do that, load the lowres orig.mgz and overlay ${hemi}.highres_${area}_labelvol_lowres.mgz label. Load the white surface and edit the label slightly making sure to add or delete the voxels as necessary so that the label is touching the surface. After making the edits, rerun the mri_vol2surf, mri_vol2label and map_label_to_surf.tcl scripts to make sure you are mapping the edited label.

'''Note:''' This script has already taken care of mapping to the surface so you can skip the "Map Label to Surface" step below.  But do pay attention to the section below on checking for registration and mapping erros.

=== For Historical Purposes - Older method that was used when starting from a .label file ===
Copy the hires label to the lowres label directory:

{{{
cp <subjid_hemi_structure>/label/?h.highres_area28.mgz  <subjid_hemi_recon>/label
}}}
Copy the map_one_roi.csh script to your subject's script directory, change the name of the subject in the script to your current subject, and run the script:

{{{
cp /autofs/space/rock_004/users/hires/scripts/map_one_ec.csh  <subjid_hemi_recon>/scripts
./map_one_ec.csh
}}}
The script looks like this

{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons

set s = I22_RH
set hemi = rh
set area = 28

cd $SUBJECTS_DIR/$s/mri/transforms
echo $s > id.dat
cat $SUBJECTS_DIR/scripts/id.dat >> id.dat

mri_label2vol --label ../../label/${hemi}.highres_area${area}.label --temp hires.mnc --o ${hemi}.highres_${area}_labelvol.mgz

mri_vol2vol --xfm ${hemi}.highres_area${area}.xfm --mov ${hemi}.highres_${area}_labelvol.mgz --targ ../orig.mgz --o ${hemi}.highres_${area}_labelvol_lowres.mgz

mri_vol2surf --srcreg id.dat --src ${hemi}.highres_${area}_labelvol_lowres.mgz --hemi $hemi --surf orig --out ../../label/${hemi}.lowres_${area}.mgz --trgsubject $s
}}}
*Make sure your subject is symlinked to /autofs/space/rock_004/users/hires/recons otherwise you will experience errors.

The script takes the highres label and creates the label as a binary volume. This will appear as transforms/?h.highres_area29_labelvol.mgz. This binary volume of the highres label is mapped to the lowres volume (orig.mgz) using the transform you saved when you mapped the highres volume to the lowres volume (?h.highres_area28.xfm). This mapped volume is called ?h.highres_area28_labelvol_lowres.mgz.

Open this volume in tkmedit with the lowres volume as your main volume"

{{{
tkmedit <subjid> orig.mgz -aux transforms/?h.highres_area28_labelvol_lowres.mgz
}}}
Draw a lable using the select voxels tool over the voxels in ?h.highres_area28_labelvol_lowres.mgz then scroll through the orig volume to see if the label you just drew follows the entorhinal cortex.  Save this label as ?h.area_28.label (will be saved in the label dir).

If you need to thicken the label later, can do:

{{{
freeview -v orig.mgz:brightness=.6 wm.mgz:colormap=heatscale -l ../label/?h.lowres_area28.label -f ../surf/?h.orig

or

scuba -v orig.mgz:brightness=.6 wm.mgz:colormap=heatscale -l ../label/lh.lowres_area28.label -f ../surf/lh.orig

Once open in scuba,if the orig surface is not aligned in the volume click the Data button on the right panel and check the box next to "Set RAS Transform from Volume"
Then to edit the label, in Data, under Data Collection choose wm.mgz and under Current ROI choose the name of your label. If you select a different color, your label should turn that color and that's how you know that your label is what is being edited.
*Be sure to save the label before exiting scuba.
}}}
== Map Label to Surface ==
The surfaces must be complete before doing this step.  (See ExvivoRecons wiki page)

To Map the volume labels to the surface"

{{{
tksurfer -white orig subjectid hemi inflated -reassign -tcl scripts/map_label_to_surf.tcl
}}}
*map_label_to_surf.tcl maps the volume labels onto the surface and closes them. *maps_labels_to_surf.csh as an example of how to map it to the surface (the script will do it for all subject)

== Check the High Res Label Mapped to the Low Res Surface ==
After mapping your hires label onto the lowres surface, there are a few ways you can check the accuracy of your registration and mapping.  One way is to view your label mapped to the lowres volume in comparison to the label on the inflated surface.  To check your mapping on the lowres volume:

{{{
cd <subjid_hemi_recon>/mri
freeview -v orig.mgx -l ../label/?h.area??.label -f ../surf/?h.orig
}}}
You can select a vertex on your surface label in tksurfer, then enter the vertex coordinated in freeview to view the exact same point on the ?h.orig surface.  This will tell you whether your lowres label is mapping to the correct surface vertices.

Another very helpful way to check the accuracy of your mapping and registration is to map your lowres surface to the hires volume.  This will allow you to see how your hires label looks in comparison to the lowres surface.  You can do this for all LH subjects or RH subjects at once using the script:

{{{
map_all_surface_to_hires_pc_volumes.csh
}}

You will have to edit the top of the script for either rh or lh subjects and for the particular roi you are mapping script looks like this:
{{{
setenv SUBJECTS_DIR /autofs/space/rock_004/users/hires/recons

set s = $argv[1]
set hemi = rh
set area = area35

cd $SUBJECTS_DIR/$s/mri/transforms

tkregister2 --xfm $hemi.highres_${area}.xfm --mov $hemi.highres_${area}.mnc --reg $hemi.highres_${area}.dat --s $s --surf --$hemi-only --noedit

mri_surf2surf --hemi $hemi --s $s --sval-xyz white --tval-xyz --tval $hemi.white.highres_${area} --reg $hemi.highres_${area}.dat $hemi.highres_${area}.mnc
}}}
Once you have changed the hemi and roi, you can run the script using the subject names as arguments for all rh or lh subjects, for example:

{{{
./map_all_surfaces_to_hires_pc_volumes.csh I29_rh_recon I24_Rh_recon I26RH_recon etc.
}}}
*You must type the subject name exactly as it appears in the lowre recon directory

The script will map the lowres surface to the hires volume using the transform you previously created to register the hires and lowres volumes.  The highres surface will be saved in the surf dir and will be called ?h.white.highres_area??.  You can load the surface in freeview to compare with your hires volume and label.

Bruce ran some stats on the labels.  This script is called:

{{{
plot_adni_thickness.m
}}}

= Other Useful Scripts =
<<BR>>(PC) Brief descriptions of these scripts are here (please add information if you use these scripts):

<<BR>>- compute_pc_hdists.csh:  <<BR>>- map_all_pcs_to_average: Maps all PC labels to the average subject (fsaverage) <<BR>>- map_all_surfaces_to_hires_pc_volumes.csh: Maps the surfaces from the lowres volumes to the hires volumes  <<BR>>- map_all_surfaces_to_hires_pc_volumes_using_bbr.csh: Maps the surfaces to the hires volumes using bb registration <<BR>>- map_pc_label_to_surf.tcl:  Maps a volume PC label to the surface  <<BR>>- map_pc_to_adni_long_subjects.csh: <<BR>>- map_pc_to_adni_subjects.csh: <<BR>>- map_pc_to_all_subjects.csh: <<BR>>- plot_pc_hdists.m: <<BR>>- render_all_pcs.csh: Do twice, once for individual pb labels on each case and once for pc labels on average <<BR>>- render_average_pc.csh: renders average pc label <<BR>>- render_average_pc.tcl: wrapper script to render average <<BR>>- render_pc.tcl: wrapper script that calls render_all_pcs.csh <<BR>>- rh.map_pc_to_adni_subjects.csh:

<<BR>>(EC) Brief descriptions of these scripts are here (please add information if you use these scripts):

<<BR>>- check_EC_labels.csh: <<BR>>- compute_ec_hdists.csh <<BR>>- compute_ec_sphere_hcdists.csh <<BR>>- ec_edits.csh <<BR>>- make_ec_template.csh <<BR>>- make_ec_template_from_one.csh <<BR>>- make_ec_template_one.csh <<BR>>- map_all_ecs.csh <<BR>>- map_ec_to_all_subjects.csh: Maps EC labels to average subject and computes the Hausdorff distances between them  <<BR>>- register_all_ec.csh <<BR>>- remake_ec_template.csh <<BR>>- render_all_ecs.csh: Render each individual EC to EC_tif <<BR>>- render_average_ec.csh: Renders the spatial maps  <<BR>>- render_subjects_ecs.csh <<BR>>- sample_ec.csh <<BR>>- make_AD_average_EC_label.csh <<BR>>- make_average_EC_surfaces.csh <<BR>>- make_avg_EC_labels.csh <<BR>>- make_EC_rgbs.csh <<BR>>- make_EC_tal_average.csh <<BR>>- map_EC_labels_to_avg.csh <<BR>>- plot_EC_distributions.m <<BR>>- register_all_EC_volumes.csh <<BR>>- sample_EC.csh <<BR>>- sample_EC_I22_RH.csh <<BR>>- sample_EC_new.csh

= EC cases =

Loading the lowres label:
{{{
cd /autofs/cluster/exvivo/rock/4/users/hires/recons
setenv SUBJECTS_DIR /autofs/cluster/exvivo/rock/4/users/hires/recons
tkmedit <subjid> orig.mgz lh.white -aux wm.mgz  -label lh.lowres_area28_surf_newv2.label
}}}

Loading the high res label:
{{{
lh.highres_area28_new.label
}}}

|| Case Name || location of lowres label || location of hires label || location of hires volume||
|| I7_ras_recon || /autofs/space/sound_003/users/ex_vivo_recons/I7_ras_recon/label/lh.lowres_area28_newv2.label ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
||  ||  ||  ||  ||
