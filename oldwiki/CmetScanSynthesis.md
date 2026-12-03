#acl WikiUserGroup:read,write,delete,revert All:

= CorticoMetrics/MGH Morpho SBIR Phase I Project =

The goal of this project is to fulfill Aim 1 of the [[https://projectreporter.nih.gov/project_info_description.cfm?aid=8977492&icde=26417798|NIH-NIND Phase I SBIR grant titled "MRI Brain morphometry for Computer-Aided Detection of Neurological Disorders"]], awarded to !CorticoMetrics LLC with a subaward to MGH to perform this work.

The aim is to develop morphometry tools that are invariant to scanner type, specifically:

 * Specific Aim 1: Demonstrate feasibility of patch-matching, deep learning and image synthesis techniques for feature extraction and contrast synthesis in MRI to make the morphometry results robust to variations in the acquisition scanner.
  * Subaim 1.1: Develop and test auto-encoders to automatically extract features from MRI volumes.
  * Subaim 1.2: Develop and test patch-matching technology to synthesize one contrast type from another.


The problem statement is: the same subject scanned on for example scanners with different field strength (e.g. 1.5T and 3T) will produce slightly different results in a consistent and biased fashion. While these effects are small, they are of the same order of magnitude or larger than the early disease effects that we seek to use as the basis of neuroradiological decision support. Thus, it is critical to develop tools to remove this source of bias, making the resulting product usable by clinicians on a wide variety of scanner platforms.

The approach is to build a training database of contrast properties of image pairs (ex. 1.5T and 3T) and then, for a given subject scanned with one of the acquisition types (ie 1.5T), synthesize an image following the other acquisition type (3T).  Measures (freesurfer) obtained from the synthesized image ideally match those of the base image (eg, the bias is removed).

In this Phase I grant, the feasibility of this approach was explored by Ender Konukoglu.  The prototype of the Random Forest-based patch-matching synthesis of 3T
images from 1.5T ones, and cross-scanner synthesis, is completed and tested on a dataset of elderly subjects:

== Datasets ==

=== Base Image Set ===

The base image set consists of 14 subjects each scanned on the following platforms:

 * GE 1.5T
 * Siemens 1.5T
 * Siemens Trio (3T)

The recon data from v5.3 forms the baseline measures, and are found here:

{{{
/autofs/space/dijon_022/users/czanner/ORIG/
                                           mprage_ge_v5.3
                                           mprage_siemens_v5.3
                                           mprage_trio_v5.3
}}}

=== Training and Test Data ===

Six experiments were conducted, in the following directory:

{{{
/autofs/space/oceanic_001/users/enderk/Data/StructureAnalogies/ScannerTransfer/HistogramEqualization_NickSTTR
}}}

First, for each of the 14 subjects, two sets of training databases of contrasts properties were created from the other 13 subjects (leave-one-out) for each of the three acquisition types (resulting in 14*2*3= 84 databases):

 * using global properties
 * using a region formed by dilating a mask of left and right hippocampus

The hippo masks are found here:
{{{
HippoMasks/
           GE
           Siemens
           Trio
}}}

and the specifications for the training data (84 files) and test data (84 files) are here:
{{{
tmp_files/
          *train*.local.p
          *train*.p
          *test*.local.p
          *test*.p
}}}

The synthesized image data is here:

{{{
Siemens2Trio/
             <subjid>_<local|global>_T1.nii.gz
GE2Siemens/
           <subjid>_<local|global>_T1.nii.gz
GE2Trio/
        <subjid>_<local|global>_T1.nii.gz

}}}

The synthesized images were created following these steps:
 1.
 1.
 1.


== Results ==

There are a total of 84 synthesized images.  Each were recon'd, and subject dir is here:

{{{
Recons/
}}}

=== Cortical Thickness Differences ===

Within the Recons directory is the script {{{plot_thickness_differences.m}}} which produce the plots shown below for the six experiments.  Each row is two experiments: a base-synthesized image comparison, constructed from global, then local (regional, ie. hippocampus) contrast properties. The solid line shows the diff between the baseline images (where bias is expected, ie, no contrast synthesis performed).  The red-dashed shows the global-contrast synthesized diff to base, and black-dashed is local (hippocampus)-contrast synthesized diff to base.  Kernel density estimate is the histogram of cortical thickness differences (using the ?h.thickness.mgz data, not ROI data).

||'''Base-Synthesized''' || '''Left Hemi Cortical Thickness Diff (mm)''' || '''Right Hemi Cortical Thickness Diff (mm)''' ||
||'''Siemens(1.5T)-Trio(3T)'''|| {{attachment:LH_ThicknessDifference_SIEMENS2TRIO-sm.png}} ||{{attachment:RH_ThicknessDifference_SIEMENS2TRIO-sm.png}}||
||'''GE(1.5T)-Trio(3T)'''|| {{attachment:LH_ThicknessDifference_GE2TRIO-sm.png}} ||{{attachment:RH_ThicknessDifference_GE2TRIO-sm.png}}||
||'''GE(1.5T)-Siemens(1.5T)'''|| {{attachment:LH_ThicknessDifference_GE2SIEMENS-sm.png}} ||{{attachment:RH_ThicknessDifference_GE2SIEMENS-sm.png}}||



=== Hippocampal Volume Differences ===

data from file Recons/Hippocampal_Volumetric_Differences.csv:
||Scanner Pair, Left Hippo Percentage Volumetric Differences||No Correction||Global Correction||Local Correction||
||GE2SIEMENS||-0.0072||-0.0198||0.038||
||SIEMENS2TRIO||0.0533||0.0801||0.0054||
||GE2TRIO||0.0477||0.1645||-0.0039||

||Scanner Pair, Right Hippo Percentage Volumetric Differences||No Correction||Global Correction||Local Correction||
||GE2SIEMENS||0.0297||0.0179||0.0021||
||SIEMENS2TRIO||0.0638||0.0841||0.0326||
||GE2TRIO||0.0899||0.0901||0.0443||

||{{attachment:GE15Siemens15.jpg}}||
||{{attachment:Siemens15Siemens3.jpg}}||
||{{attachment:GE15Siemens3.jpg}}||

{{attachment:plotdata.m}}

== TODO ==

 * create population histograms from all platforms (1.5, 3, siemens, ge, philips) the idea being that no references needs to be chosen
 * see pyhton scripts to figure out how to create histogram 'databases' indepnndent of synthesis
 *  look into brainmask as a 'region'
 * create thickness difference maps displayed on surface (one for global, one for regional, each hemi)
