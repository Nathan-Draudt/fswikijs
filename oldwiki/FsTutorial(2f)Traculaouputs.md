= Tracula Outputs =

== Ouputs from FSL's dtifit ==

=== Outputs in Native space ===

These are the results of the ouputs from FSL's dtifit. Some of these outputs can be used for Voxel based and ROI-based group analysis. These images can be found in the following directory 

Please type the following in the terminal:

----
{{{

($DT_DIR) has to be defined before. 
 
cd /$DT_DIR/dmri/

}}}
----

The following are ouput images from FSL's dtifit
  1. dtifit_FA.nii.gz - Fractional Anisotropy
  1. dtifit_MD.nii.gz - Mean Diffusivity
  1. dtifit_MO.nii.gz - Mode of the Anisotropy
  1. dtifit_S0.nii.gz - Non-Diffusion weighted image
  1. dtifit_L1.nii.gz - Primary Eigen Value
  1. dtifit_L2.nii.gz - Secondary Eigen Value
  1. dtifit_L3.nii.gz - Tertiary Eigen Value
  1. dtifit_V1.nii.gz - Primary Eigen Vector
  1. dtifit_V2.nii.gz - Secondary Eigen Vector
  1. dtifit_V3.nii.gz - Tertiary Eigen Vector

All these images are in their native space. If you'd like to do your group analysis in cvs or mni space, Please continue to read below for instructions:

To view the Fractional Anisotropy image in freeview type in the following in your terminal

----
{{{

freeview dtifit_FA.nii.gz

}}}
----

//Maybe insert a picture here//

=== Outputs in CVS Space ===

The Diffusion Tensor Reconstruction files from FSL's dtifit in CVS space can be found in the following directory. The normalization of the tensor reconstruction images have been done through both FSL's FLIRT and an in-house registration algorithm BBREGISTER (Can be performed only if your have Freesurfer Reconstructions)


To check the registration of the FA image (by both BBREGISTER and FLIRT) to the CVS template in freeview do the following

----
{{{

cd /$DT_DIR/dmri/cvs/

To Check registration between FA image (using bbregister) and CVS template:

freeview -v $FREESURFER_HOME/'cvstemplatedir(has to be replaced with the actual path in the distribution'/avg35rerun(or the final cvs template name).nii.gz dtifit_FA.bbr.nii.gz

To Check registration between FA image (using flirt) and CVS template:

freeview -v $FREESURFER_HOME/'cvstemplatedir(has to be replaced with the actual path in the distribution'/avg35rerun(or the final cvs template name).nii.gz dtifit_FA.flt.nii.gz

}}}
----

//Insert a picture here//

To see the correspondence between the FA in CVS space and the CVS template, toggle between the two images (more explanation and demo from freeview needed? Ask Allison how to do it)

=== Outputs in MNI space ===

To check the registration of the FA image (by both BBREGISTER and FLIRT) to the MNI template in freeview do the following

----
{{{

cd /$DT_DIR/dmri/mni/

To Check registration between FA image (using bbregister) and MNI template:

freeview -v $FSLDIR/data/standard/MNI152_T1_1mm_brain.nii.gz dtifit_FA.bbr.nii.gz


To Check registration between FA image (using flirt) and MNI template:

freeview -v $FSLDIR/data/standard/MNI152_T1_1mm_brain.nii.gz dtifit_FA.flt.nii.gz

}}}
----

//Insert a picture here//

To see the correspondence between the FA in CVS space and the CVS template, toggle between the two images (more explanation and demo from freeview needed? Ask Allison how to do it)
