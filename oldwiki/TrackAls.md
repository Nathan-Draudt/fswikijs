#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''

<<TableOfContents>>
= TRACK-ALS Project =

== Location of Data ==
=== DICOMs ===
DICOMs will be transferred to the following directory by the TRACK-ALS team, with a subdirectory for site where the scans occurred (MGH or Methodist):

{{{
/autofs/cluster/atassigp/TRACK-ALS/DrBruce 
}}}

They can also be downloaded through Globus if necessary (see [[TrackAls#Transfer data using Globus|below]]), but this hasn't been needed as of Feb 2017. 

=== Recons ===
Recons are located here:
{{{
/autofs/cluster/atassigp/TK-ALS/ALS/subjects/v6.0.0
}}}

These have been processed with !FreeSurfer v6.0. Notes about the subjects are on a Google spreadsheet. Ask Lee or Emma for access to this. 

==== Editing plans ====
===== February 2017 =====
The GE team wants the initial recons (cross-sectionally processed, unedited) to do an initial analysis. 

Our plan would be to inspect for basic accuracy, then go through in more detail and edit the data once all images have been collected for a given subject. Also, for more robust and reliable measures we would want to process the subjects using the FS longitudinal stream. Once all timepoints for a given subject are acquired, it could be processed longitudinally.

Bruce suggest running the subjects with the FLAIRpial option to see if this improves surfaces. There were some minor skullstrip and dura/vessel edits that may be improved by this option.  These need to be compared to see which gives better results.

About half the MGH recons show non-isotropic resolution (0.5x0.5x0.9), which may be due to post acquisition upsampling. Additionally, all these images have different scan parameters (TR/TE/TI). Luca was asked about this to check if the normal DICOMs could be recovered, what is the ideal scan parameters, and whether the images from different scan parameters can be directly compared.

== Transfer data using Globus ==
DICOMs can be downloaded through Globus, a data transfer service.  This service is also used to transfer recons to GE for further analysis.  Sign up for an account, and download the client [[https://docs.globus.org/how-to/globus-connect-personal-linux/|here]].  After that, email Karl Helmer (helmer [at] nmr...) with your Globus account ID and he will give you access.  To transfer data, go to: https://www.globus.org/app/transfer

The endpoint to transfer from is:
{{{
trackals#martinosglobus
}}}

Note it is to check the box to encrypt the transfer, and to tar and compress recons before sending them through Globus.  This service works better with large files than with the many smaller files that are created during recon-all.  If sending a large number of subjects, you can tar the entire group of them, or if sending a small number of subjects just tar their individual folders.  Here is an example command:
{{{
tar -cvzf output_file_of_tarred_subjects.tar.gz directory_containing_subjects
}}}
