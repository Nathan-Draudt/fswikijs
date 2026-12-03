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
mri_cvs_data_copy - Packs and copies files that are required for mri_cvs_register.

= Synopsis =
mri_cvs_data_copy --subjid arg1 --olddir arg2 --newdir arg3

= Arguments =

== Required Flagged Arguments ==
||--subjidsubjid|| subjid for subject to be moved / registered||
||--olddir dir  || directory where data (FS reconned output files for the subject) is currently located in ||
||--newdir dir  || directory where data (FS reconned output files for the subject) should be moved to ||


== Optional Flagged Arguments ==
||  --version    || print version and exit ||
||  --help       || print help and exit ||


= Bugs =
None

= See Also =
[[mri_cvs_register]], [[mri_cvs_check]]

= Links =
FreeSurfer

= References =

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
LillaZollei
