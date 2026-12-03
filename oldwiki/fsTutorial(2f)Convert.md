[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/morphAndRecon previous]

== Data Conversion and Correction ==

Before the preprocessing steps can begin, the raw data from the scan must be converted into a format recognised by FreeSurfer.  The output of the data conversion and correction step is a set of 256 images: $SUBJECTS_DIR/$SUBJ_ID/mri/orig/COR-###.  

[wiki:Self:fsTutorial/CORFormat The COR Volume Format]  

=== Converting Scans to COR format ===

The mri_convert program takes data from the native scanner format and converts it into the COR format, which represents the data as 256 coronal slices.  If there are multiple acquisitions, they will be directly averaged, and will not include motion correction.

The mri_convert program will attempt to recognize the format of the data based on the file name (e.g. files that end in .img are assumed to be in SPM Analyze format).  The user can also explicitly set the type of file.

The mri_convert program is run from the subject's mri/orig directory.  The usage for mri_convert is:

"mri_convert <in volume> <out volume>"

where <in volume> is the first file that appears in each acquisition directory.  For example, if your first image is named I.001, you would run the following commands:

{{{
cd mri/orig/002
mri_convert I.001 .
}}}

'''Exercise: Convert a DICOM volume into mgz format''' [[BR]]

[waiting for DICOM volume]
take DICOM vol; run mksubjectdirs; use mri_convert; use tkmedit subjid orig to view

=== Motion correction ===
    
The AFNI motion correction package is included with FreeSurfer.  The AFNI binaries used are: to3d, adwarp, 3drotate, 3dvolreg, mri_convert, and mri_average.  Multiple scans are averaged together and rotated/aligned to match each other, generating an averaged, motion corrected volume.

=== Multiple acquisitions ===

If multiple acquisitions exist, each acquisition needs to be placed in its own directory under the subjects mri/orig directory. For example, if the subject Bert had three structural acquisitions to be used for the reconstruction, you would run the following commands from the prompt to make an appropriate directory for each of the three acquisitions or runs:

{{{
cd bert/mri/orig
mkdir 001
mkdir 002
mkdir 003
}}}
 
Copy or move the data from each of the three runs from the original disk space where you keep the raw data, into the appropriate directory.

