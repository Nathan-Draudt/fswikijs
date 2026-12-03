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
mkxsubjreg - creates new registration matrix between functional and orig volumes

= Synopsis =
mkxsubjreg --srcreg <srcreg.dat> --targreg <targreg.dat>

= Arguments =
== Positional Arguments ==
none

== Required Flagged Arguments ==
|| --srcreg <srcreg.dat> ||
|| --targreg <targreg.dat>||

== Optional Flagged Arguments ==
|| --targsubj <subjid> || default is talairach ||
|| --xfm <xfmrname>  || xfm file name relative to transforms ||
|| --sd <subjects_dir>  || default is env SUBJECTS_DIR ||
|| --fvol <funcvol>  || path to example functional volume ||
|| --help ||
|| --version ||

= Outputs =
??

= Description =
mkxsubjreg creates new registration matrix that maps from the functional volume of the source subject to the orig of the target subject through the talairach transform.

= Examples =
== Example 1 ==
??
== Example 2 ==
??

= Bugs =
??

= See Also =
??

= Links =
FreeSurfer, FsFast

= Methods Description =
??

= References =
??

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
DougGreve
