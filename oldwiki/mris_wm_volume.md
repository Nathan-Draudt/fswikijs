## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting
'''Index''' <<TableOfContents>>

= Name =
mris_wm_volume

= Synopsis =
mris_wm_volume <subject> <hemi>

= Arguments =
== Positional Arguments ==
|| <subject> || subject ID || name of subject/case to process ||
|| <hemi> || brain hemisphere || designate which hemisphere to use ||

== Optional Flagged Arguments ==
|| -v || verbose terminal output ||
|| -SDIR || subject's directory ||
|| -white || white matter surface ||
|| -aseg || volume to determine non-wm voxels in sub-cortical regions ||

= Description =
This program computes the volume of the enclosed ?h.white surface, ignoring non-wm voxels in the aseg.

= Example =
{{{
mris_wm_volume 099 lh
}}}
This example outputs the white matter volume for the left hemisphere of subject 099.  

= Bugs =
None

= See Also =
[[mris_volume]]

= Links =
FreeSurfer, FsFast

= Reporting Bugs =
Report bugs to < analysis-bugs@nmr.mgh.harvard.edu >
