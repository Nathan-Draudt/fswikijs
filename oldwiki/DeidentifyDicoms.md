#acl LcnGroup, SamMehl:admin,read,write,delete,revert
''This page is readable only by those in the LcnGroup.''
<<TableOfContents>>

= Overview =
It may be necessary to remove protected health information (PHI) from DICOM files before sharing them with collaborators or distributing them to lab members who don't have IRB approval.  The MRI images themselves can be defaced, so that the subject's face can't be identified from the image, or the DICOM header can be de-identified so that they no longer contain PHI.

= Defacing MRI images =
[[mri_deface]] is included in Freesurfer, and can be used to deface DICOMs.  A wrapper around this command, {{{deface_subject}}} can be used to deface the {{{orig.mgz}}} volume of a subject in the {{{$SUBJECTS_DIR}}} with the following syntax:
{{{
deface_subject <subject>
}}} 

FYI: if you run deface_subject on a subject with a completed recon, only the orig.mgz will be defaced.  The volumes in ./mri/orig and other volumes are not defaced. If you are starting a recon from scratch with the defaced orig.mgz then the output volumes from recon-all should all be defaced.  Be sure you don't include the ./mri/orig folder with the original ###.mgz volumes that haven't been defaced if you plan to share these files with someone else who doesn't have rights to this information!

= De-identifying DICOM headers =

Some scripts have been developed to de-identify DICOM headers here:
{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/matlab/
}}}
Details about these scripts can be found in the {{{README}}} file, or below.

== Meta data / scan data ==
{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/matlab/acq_params_check.m
}}}

Prompts you for the folder which has subfolders (corresponding to different subjects/scans), each with dicom files within them.  Finds the first dicom file in each sub-folder and prints out several header fields which you can then copy to a spreadsheet to save.  The structure of this folder is what it is basically expecting: {{{/autofs/cluster/fhs/Incoming_FHS_cases/090711}}}

== View any dcm header info ==
{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/matlab/dcm_icheck.m
}}}

Prints to screen all fields stored in dicom header.  If there is some field you want to include in the meta data code above, or a field you want to anonymized in the code below, just find the appropriate field name and add it similar to the other fields in the code.

ex: {{{dcm_icheck('5.dcm')}}}  OR could be path to a dicom file

== Anonymize dicoms ==
{{{
/autofs/cluster/exvivo/rock/4/users/hires/scripts/matlab/dcm_header_clean.m
}}}

Prompts you for folder containing dicoms to be anonymized.  Creates a subfolder within called 'anonout' with anonymized dicoms, which does not overwrite original dicoms.  It will overwrite dicoms in anonout if the program is re-ran, however.

You can double-check the anonymized dicoms, or do a before/after comparison by running this FS command:
{{{
mri_probedicom --i test.dcm >> HEADER
}}}

Output from {{{mri_probedicom}}} is written to the file {{{HEADER}}} in the present directory.

= See also =
BIRND-UP, an alternative anonymizing and defacing pipeline

https://surfer.nmr.mgh.harvard.edu/fswiki/BIRND-UP

!DicomCleaner, a browser based tool for cleaning selected data from DICOM headers

http://www.dclunie.com/pixelmed/software/webstart/DicomCleanerUsage.html
