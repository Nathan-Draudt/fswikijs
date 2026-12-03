## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

'''Index'''
<<TableOfContents>>


= Name =
mri_cvs_check - Checks whether all the files that are required by mri_cvs_register exist. Set the SUBJECTS_DIR properly before running this script!

= Synopsis =
mri_cvs_check --mov arg1 --template arg2 

= Arguments =

== Required Flagged Arguments ==
||--template subjid|| subjid for subject to be moved / registered||Subject id of the subject (as found in SUBJECTS_DIR) whose scan is to be moved in registration with that of the template. ||
||--mov subjid||subjid for subject to be kept fixed (template)|| Subject id of the subject (as found in SUBJECTS_DIR) whose scan is to be used and the template / target for the registration.||

== Optional Flagged Arguments ==
||  --version    || print version and exit ||
||  --help       || print help and exit ||


= Bugs =
None

= See Also =
[[mri_cvs_register]], [[mri_cvs_data_copy]]

= Links =
FreeSurfer

= References =

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
LillaZollei
