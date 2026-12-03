#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Zilles-Data.aspx
----
<<BR>>
<<BR>>

see also InferringArchitectonics , BrodmannAreaMaps

'''Things to check for in a new Zilles dataset'''

-check if the volumes have been left right reversed or if the orientation is okay by checking the MRI data against any gross photos of that case ID.

-if there are labels with the volume, check if the labels overlap with the volume and whether the labels follow the folds of the brain. Sometimes it can happen that the labels and the MRI volume can be in different coordinates. If that's the case, try converting them to the same space and then overlap the labels.

-if the labels are overlapping on each other or extending outside the brain (which is an issue that needs to be brought to Bruce's attention)

'''Data processing'''

Zilles data is in this directory

{{{
cd /autofs/space/tensor_007/users/zilles
}}}

Here are a few paths to Niranjini's notes on Zilles data, for documentation purposes. Some of it is not relevant anymore. 

{{{
/autofs/space/tensor_007/users/zilles/NOTES
/autofs/space/tensor_007/users/zilles/Notes_NR
/autofs/space/tensor_007/users/zilles/scripts/Zilles_BAs_parcellation.sxw
/autofs/space/tensor_007/users/zilles/scripts/zilles_new_bas_notes
}}}

In 2009, we determined by cross referencing the MRI data with the gross photos of those brains, that the whole brain MRI data we received from Dr.Zilles's group was left right reversed. The data was in analyze format before we used mri_convert to convert it into .mgz format. Here's the documentation on how we determined the whole hemi data we got from them was left right reversed.

{{{
ooffice /autofs/space/tensor_007/users/zilles/zilles_data_2.doc
}}}

The corresponding gross photos which were used verify whether the MRI data was reversed, are here.

{{{
cd /autofs/space/tensor_007/users/zilles/new_cyto_data/pmphotos
}}}

Original whole hemi low resolution MRI data is here

{{{
cd /autofs/space/tensor_007/users/zilles/new_brains
/autofs/space/tensor_007/users/zilles/pm_all_histo_recon_lin2StdMNI.tar.gz
}}}

pm13995, pm14686, pm1494, pm1696, pm18992, pm20784, pm2431, pm28193, pm295, pm38281, pm54491, pm5694, pm6895, pm7186 are the whole hemi lowres MRI scans which were reconned to generate the surfaces and also the datasets that had BA labels. The datasets with extension .lrrev are the left-right reversed datasets, details of which follow.

Documentation briefly explaining the BA labels and relevant publications is here

{{{
gedit /autofs/space/tensor_007/users/zilles/scripts/new_cyto_areas_080109.txt
}}}

BA labels of the Zilles data are in various locations and are listed here in chronological order (as per the time stamps on the directories). Please note that these are the original labels i.e. before conforming or left right reversing.

{{{
/autofs/space/tensor_007/users/zilles/ba_maps_lin2StdMNI.tar.gz
/autofs/space/tensor_007/users/zilles/visual_areas_v1_v2_lin2StdMNI.tar.gz
/autofs/space/tensor_007/users/zilles/other_areas_v21112006.tar.gz
/autofs/space/tensor_020/users/hires/more_BAs_07_03_2007
/autofs/space/tensor_007/users/zilles/pmJuelichNewData_07_09_2007
/autofs/space/tensor_020/users/hires/moreareas_lin2stdMNI
/autofs/space/tensor_007/users/zilles/new_cyto_data
}}}

Labels in /autofs/space/tensor_007/users/zilles/new_cyto_data are conformed, left right reversed and saved in

{{{
cd /autofs/space/tensor_007/users/zilles/new_exvivo_labels_conf_lrrev
}}}

Before any edits are done on the labels, the labels for each subject need to be left right reversed and conformed if need be using the following script.

{{{
/autofs/space/tensor_007/users/zilles/scripts/lr-reverse
}}}

FreeSurfer Look up table created to include some of the new labels that are in the set /autofs/space/tensor_007/users/zilles/new_cyto_data is

{{{
/autofs/space/tensor_007/users/zilles/FreeSurferColorLUT_new.txt
}}}

If there are any new labels that aren't in this table, edit this to include the label by giving it a unique rgb value.
The next step is to combine the labels into one volume using the following script. 

{{{
/autofs/space/tensor_007/users/zilles/scripts/combine_new_bas.m
}}}

The script looks like this (as an example):

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

vols = str2mat('pm14686_Brodmann_1_b_lin2StdMNI.mgz',...
               'pm14686_Brodmann_2_b_lin2StdMNI.mgz',...
               'pm14686_Brodmann_3a_b_lin2StdMNI.mgz',...
               'pm14686_Brodmann_3b_b_lin2StdMNI.mgz',...
               'pm14686_Brodmann_V5_b_lin2StdMNI.mgz') ;

labels = [410, 411, 412, 413, 414];

nlabels = size(labels,2) ;

for l=1:nlabels
        fname = remove_spaces(vols(l,:)) ;
        disp(sprintf('processing %s', fname));
        [tmp,M,mr] = load_mgh(fname);
        if (l == 1)
                v = zeros(size(tmp)) ;
        end
        i = find(tmp > 0) ;
        v(i) = labels(l)*ones(size(i)) ;
        clear('tmp') ;
end


save_mgh(v,'More_Brodmann_Areas.mgz', M,mr);

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Replace the label names given as an input to the 'vols' variable with the appropriate label file names that you want to edit. The segmentation IDs given as input to the 'labels' variable are taken from the FreeSurfer Lookup table. Note that you might have to use your own LookUp table if these are new labels that you are working on and are not available in public distribution table yet. You can do this by making a copy of the standard LookUp table in your working directory and making new entries for the Brodmann areas and assigning them unique segmentation ID numbers and RGB values. 

Note: sometimes while running the above script, you might get an error which is something like 'processing pm14686_Brodmann_1_b_lin2StdMNI.mgz
ERROR: could not open /tmp/tmp7278357.mgh for reading'. The MATLAB mgh reader we have, when it sees a .mgz extension, it tries to first gunzip it in a temp directory /tmp/ and then reads that .mgh file. To bypass this error, try running the following command for all input label files

{{{
mv pm14686_Brodmann_1_b_lin2StdMNI.mgz pm14686_Brodmann_1_b_lin2StdMNI.mgh.gz

gunzip pm14686_Brodmann_1_b_lin2StdMNI.mgh.gz
}}}

Make sure to rename the files in the above MATLAB script accordingly.

The combined volume thus formed from the above MATLAB script is a .mgz segmentation volume that can be viewed with the appropriate color maps. Then load the orig volume with the surfaces and overlay the segmentation volume with customized LookUp Table (if you created one); then make edits if the segmentation does not touch the surface of the brain such that the segmented labels touch the surface. While making the edits, make sure that the labels are not overlapping and they are not extending outside of the brain. This indicates that there is something wrong with the labels (also inform Bruce and Allison about this). After the edits, save out the edited volume.

Run the following script to parcellate it onto the surface creating a .annot file.

{{{
/autofs/space/tensor_007/users/zilles/scripts/sample_parc_BAs.csh
}}}

Modify the script with appropriate file names and paths.

The above script will make a .annot file of the parcellation for each hemi. Open an inflated surface and load the annotation file to check whether the edited labels look okay. If you think they need further editing, edit the .mgz file and run the sample_parc_BAs.csh again to create the annotation file to include the latest edits. When you are happy with the labels, the next step is to convert the annotation file into individual labels so they can dilated and eroded.

To convert the annotation file to individual labels, run

{{{
/autofs/space/tensor_007/users/zilles/scripts/annot_to_labels.csh
}}}

Then run the following script which dilates and erodes the labels 5 times. Make sure to change the label names in the scripts to include the ones you are working on. map_BA_labels_to_surf.csh scripts calls map_BA_labels_to_surf.tcl. Depending on the hemi and the labels you are processing, make sure to change the names accordingly in map_BA_labels_to_surf.tcl. If you'd like to differentiate the dilated and eroded labels from the original labels, save them with some sort of extension.

{{{
/autofs/space/tensor_007/users/zilles/scripts/map_BA_labels_to_surf.csh
}}}

To convert the dilated and eroded labels back to an annotation file, run
{{{
/autofs/space/tensor_007/users/zilles/scripts/annot_to_labels.csh
}}}

'''Issues with the dataset'''

However we've discovered some issues with the datasets (the data in 'new_cyto_data' directory and datasets sent after that) which are explained below. 

-An issue with the datasets was when we left right reversed the datasets, the talairach volume used for registration was oriented correctly originally but was reversed when we reversed the other volumes. Anastasia figured this out and corrected it. The resulting datasets are named pm*.lrrerev 
But this is just for something Anastasia was working on. Please use the files in pm*.lrrev.

-Dataset pm14686's labels did not align very well with the folding pattern of the brain and we think we might not have the right set of labels for that dataset. We also found that in most of the subjects, the labels overlap or go outside the brain further than could be reasonably attributed to registration errors. Dr.Harmut Mohlberg worked on this issue and the first set of labels sent for subject pm14686 but they had the same issue where the labels were extending outside of the brain.
Data's here.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_corrected
}}}

Dr.Mohlberg corrected these errors again and sent us another set of labels for subject pm14686 along with the whole brain MRI volume (pm14686histo_lin2StdMNI.nii.gz). The labels and the volume were in different coordinates but they aligned very well after copying the parameters from the volume to the labels (of LH) using mri_copy_params and the overlapping issues and the labels extending outside of the brain are not present in this set of labels. But one of the labels (label 5ma) was extending into the other hemisphere. Zilles group was informed about it. Data's here.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_corrected_2
}}}

labels (of LH) after running mri_copy_params to copy parameters from the volume to the labels (as mentioned above) are here for your reference. Please note that for testing purposes, only LH labels have been run with mri_copy_params so far. RH labels haven't been run with mri_copy_params yet.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_corrected_2/mgz_labels/
}}}

We received another set of corrected labels in April, 2013 for subject IDs pm13995, pm1494, pm1696, pm20784, pm295, pm34083. pm34083 is a new dataset that we haven't received before. We just received the labels for this but no volume. Zilles group have been informed about this but we haven't heard from them about it nor received the volume without which we won't be able to edit or map the labels. The data is saved here.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_042913/
}}}

''Datasets pm13995, pm1494:''

We also received the whole brain volume for this dataset although this was sent to us couple of years ago. We also received new set of labels with the new volume. Unlike the previous set of labels we received, these labels seem to align well with the new volume although they very slightly extend outside the brain. And also unlike the previous volume, the new volume seems to be in correct orientation i.e. it's not left right reversed. But this new volume and he left right reversed old volume we received (although the same brain) weren't aligned and seemed to be in different coordinates. Bruce suggested running bbregister.

''pm1494 as an example:''

/autofs/space/tensor_007/users/zilles/cyto_data_042913/pm1494structures/pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27.nii.gz is the new volume we received. This volume is conformed and the conformed volume (using mri_convert -c) is pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf.nii.gz. pm1494.lrrev in the directory /autofs/space/tensor_007/users/zilles corresponds to the old volumes we received for pm1494. 

{{{
setenv SUBJECTS_DIR /autofs/space/tensor_007/users/zilles

cd /autofs/space/tensor_007/users/zilles/cyto_data_042913/pm1494structures

bbregister --s pm1494.lrrev --mov pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf.nii.gz --t2 --init-fsl --reg register_conf.dat \
--o pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf_resampled.nii.gz
}}}

The next step is to use this register_conf.dat generated from bbregister in the mri_vol2vol command.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_042913/pm1494structures

mri_vol2vol --mov pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf.nii.gz --targ pm1494histo_histcorr_lin2colin_LRreversed.mgz \
--o pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf_vol2vol.nii.gz --reg register_conf.dat --no-resample

pm1494histo_histcorr_lin2colin_LRreversed.mgz is same as the orig.mgz volume in /autofs/space/tensor_007/users/zilles/pm1494.lrrev/mri/
}}}

To view the result,

{{{
freeview -v pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf_vol2vol.nii.gz pm1494histo_histcorr_lin2colin_LRreversed.mgz
}}}

Although the volumes align, there's a slight shift. But when the values in the register_conf.dat file are rounded to the nearest integer (register_conf_modified.dat) and after running mri_vol2vol, the volumes align very well and there's no shift anymore. To view this result,

{{{
freeview -v pm1494histo_invNlin_corr_small_histcorr_pad_lin2colin27_conf_modified_vol2vol.nii.gz pm1494histo_histcorr_lin2colin_LRreversed.mgz
}}}

Similar command and modified register file works for pm13995 as well. 

''Datasets pm1696, pm2431, pm295, pm20784:''

We received these volumes and labels few years ago. We received the volumes again and also new set of labels. But for pm20784 we just received the volume but no labels. The above commands yielded a close registration but not perfect. Doug tried the registration with 12 degrees of freedom and registration seems to improve a bit. Here's the command to view the new labels on the old volume.

{{{
cd /autofs/space/tensor_007/users/zilles/cyto_data_042913/pm1696structures/labels

setenv SUBJECTS_DIR /autofs/space/tensor_007/users/zilles

mri_vol2vol --mov 3a_l_pm1696histo_nlin_small_pad_lin2colin27.nii.gz --reg reg.dof12.dat --fstarg --o anat.3a_l_pm1696histo_nlin_small_pad_lin2colin27.nii.gz --no-save-reg \
--interp nearest

tkmedit pm1696.lrrev orig.mgz -seg ./seg.anat.mgh seg.lut -opacity 1 -surfs
}}}
