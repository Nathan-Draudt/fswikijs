#acl CmetFcdGroup:read,write,delete,revert All:
''This page is readable only by those in the CmetFcdGroup.''

See also: CmetFcdProject <<TableOfContents>>

= FCD Analysis Workflow =
This page describes the basic workflow for using the FCD detection software (developed under [[CmetFcdProject|this project]]).  There are four stages to the workflow, described below.  It begins with gathering the T1/T2/FLAIR MRI data and label data (if available) used by the tools, and converting/renaming/copying following our conventions. Then, the subject data is run through the standard freesurfer recon-all stream (using T2/FLAIR data if available).  Followed by additional special processing to create the 'cached' data of potential FCDs, to be viewed in the final stage: freeview.

There is an optional stage of preparing data which shows known locations of FCDs, either as labels created by a neuroradiologist, or MRIs of post-resection scans (where the FCD is presumed to be the resected area).  This data can be loaded in freeview to visually ascertain whether the tool properly detected the FCD.

== Data Staging - DICOM to SUBJECTS_DIR ==
The FCD tools operate within the standard freesurfer directory structure.  The first stage is extracting relevant data from the raw patient data set, which could be DICOM files, or possibly Nifti files (.nii) if the data is received as de-identified data.  From this set, what's needed are the following:

 * '''T1''' - an mprage or spgr that is ~1mm iso.  if multiple images available, then pick the one with greatest gm/wm contrast and no motion artifacts.  if contrast is poor, and there are multiple images, then pick two (or three) as long as there are no artifacts.
 * '''T2 or FLAIR iso''' - a T2 or FLAIR that is ~1mm iso, for use in refining pial surfaces (as these images show dura, which T1 does not)
 * '''T2 or FLAIR sag/cor/ax''' - a thick-slice T2 or FLAIR, where one of the planes is hi-res (0.5mm) and a slice is something like 5mm.  the hi-res slice will be coronal, axial or sagittal. these are not used by freesurfer in a recon, but should be included in the subject's dir for later use by a radiologist to identify an FCD using freeview.

Familiarity with creating a scan.log file (using unpacksdcmdir or dcmunpack) is assumed, facilitating the selection of the proper T1/T2/FLAIR images. Use mri_convert to convert a DICOM/nifti file (from the above categories) to mgz and give it a 'standard' name.  Here's some standard name examples:

 * 003.mgz, 009.mgz - these are two iso T1s, from series 0003 and 0009 (note the .mgz file naming, noting that T1 inputs do not need to start with 001 or be incremental, only ###.mgz).
 * T2raw.mgz or FLAIRraw.mgz - this is the name of the iso T2 or FLAIR
 * T2corraw.mgz, T2axraw.mgz, FLAIRaxraw.mgz, etc. - names of coronal or axial thick-sliced T2 or FLAIR.  these will become T2cor.mgz, etc. after a bbregister operation described later.  the pattern in naming here is: <T2|FLAIR><cor|ax|sag>raw.mgz.

Once these .mgz files are created, put them in the usual fs mri orig directory, eg. <subjid>/mri/orig  (created using mkdir -p <subjid>/mri/orig).

== FS recon-all -all ==
Now the data is ready for freesurfer recon-all processing.  We don't need the -i or -T2 or -FLAIR flags, since we've already performed that manually.  If an iso-T2 exists, run this:

{{{
recon-all -s subjid -all -T2pial -parallel
}}}
if an iso-FLAIR exists, run:

{{{
recon-all -s subjid -all -FLAIRpial -parallel
}}}
Note that {{{-parallel}}} was added, but this is optional (use it when you have multiple cores available).

If an iso-T2 or iso-FLAIR does not exist, then don't include the -T2pial or -FLAIRpial flag, but definitely use them if available, as these noticeably improve the pial surfaces in regards to eliminating dura defects.  A defect in the cortical surface from dura will appear as an FCD because cortical thickness will be much greater (because dura is being included as cortex, when it's not).

It's good practice to include a table on a wiki page, or in a spreadsheet, on the quality of the recon's when they finish.  Of course, edit per freesurfer instructions to clean-up bad areas.

== Post-processing ==
=== FCD Thickness Differences ===
After recon-all processing is complete and surfaces inspected, run this script ([[attachment:fcd-postprocess-thickness.csh]]) on each subject to generate the FCD cache data for loading into freeview.  In this example, let's assume you've set the SUBJECTS var to contain the list of subjects that compose your set:

{{{
foreach s ($SUBJECTS)
    fcd-post-process-thickness.csh $s |& tee -a $SUBJECTS_DIR/$s/scripts/fcd-post-process-thickness.log
end
}}}
Note that this script is not currently parallelized (as of May2017) so it will consume about an hour per subject. In the /surf directory of a subject, look for the file {{{lh.thickness.rh_minus_lh.smooth0.mgz}}}, which is the last file that it produces (also confirm the time/date is what you expect, in case this script has been run on some prior occasion).

=== Thick-slice T2/FLAIR ===
Mentioned in the data staging section was the possibility of using thick-slice T2 or FLAIR data.  The freesurfer stream and the fcd post-processing script do not use this data, but it is useful when using freeview.  Recall that if for instance, a thick-slice T2 coronal image was available, then it was converted/named to T2corraw.mgz and stored in mri/orig.  Now we need to use bbregister to register/reslice that data into the T1 'conformed' space used in freesurfer, so that it is aligned with detected FCDs (if any).  To do this, using the example name we mentioned (T2corraw.mgz), run this:

{{{
cd $SUBJECTS_DIR/<subjid>/mri
bbregister --s <subjid> --mov orig/T2corraw.mgz --reg T2corrawToOrig.lta --init-best --t2 --o T2cor.mgz |& tee -a ../scripts/bbregister.log &
}}}
== Viewing FCD Results in freeview ==
To view results for a subject:

{{{
cd $SUBJECTS_DIR
freeview -fcd $PWD subjid
}}}
The {{{-fcd}}} flag included with freeview here will load specific files, created by the data staging and fcd-post-process-thickness scripts.

== Known-FCD data ==
Handling of data containing locations of FCDs, in the form of manual labels (created by a neuroradiologist) or MRI data following resection of area believed to be an FCD.

=== Manual labels ===
See 'FCD Labeling Workflow' section below.

=== Post-resection scan ===
If a post-resection scan is available, to create a registered version of it (to allow confirmation of whether the detector found this location), put the original scan in the mri/orig directory and follow this example, run from the mri dir of the subject:

{{{
cd $SUBJECTS_DIR/<subjid>/mri
bbregister --s 0010 --mov orig/t1-003-resected-2014.mgz --reg 003resToOrig.lta --init-rr --t1 --o T1-resected-2014.mgz |& tee -a ../scripts/bbregister.log &
}}}
== Hit/Miss task ==
----
= FCD Labeling Workflow =
== Identify data and labelers ==
 * acquisition specs detailed earlier (eg. hi-res T1 and FLAIR)
 * gather MRI data of patients with known or suspected FCDs
 * purposes of MRI data for the Cmet/MGH FCD project:
  * algorithm development:
   * training classifier on surface-labels of FCDs
   * creating of ROC plot showing sensitivity/specificity
  * tool validation - hit/miss (at desired TPR/FPR)
 * MRI data may contain FCDs based on:
  * resected tissue undergoes pathology testing, where FCD type (I, IIa, IIb, etc) is confirmed
  * determination by radiologist inspection of T1/T2/FLAIR imaging only (tissue not resected, FCD not path-confirmed)
 * labeler must have prior skill in radiological inspection of FCDs

== Instructions to labelers ==
 * use freeview to load MRI data (typically DICOM, but doesn't have to be)
 * use freeview ROI creation functionality to label each voxel that appears dysplastic (a potential FCD)

== Types of label files ==
(volume: .label and .mgz; surface: .label)

== Name/type of labeled image ==
 . eg. drawn on T1 or FLAIR

== Label file conversion to 'freesurfer'-space ==
== Viewing ==
== Label editing ==
vol-to-surf-to-vol mapping
