## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

<<Navigation(children)>>
'''Index'''
<<TableOfContents>>


= Name =
mris_average_curvature - add a template into an average surface.

= Synopsis =
mris_average_curvature [-s] [-o] inputcurvfile hemi surface subject ...  outputcurvfile 

= Arguments =
== Positional Arguments ==
|| inputcurvfile || input curv file ||
|| hemi || hemisphere ||
|| surface || surface ||
|| subject ...  || subject ||
|| outputcurvfile ||output curv file ||

== Required Flagged Arguments ==
none

== Optional Flagged Arguments ==
|| -s || causes the last parameter to specify the directory in which to write the statistical maps||
|| -o || override last subject as the output surface||
|| -s cond# ||   generate summary statistics and write them into sigavg<cond #>-<hemi>.w and sigvar<cond #>-<hemi>.w||

= Outputs =
||outputcurvfile || the output curvature file will be painted onto the last subject name specified on the command line||

= Description =

= Examples =
== Example 1 ==
??
== Example 2 ==
??

= Bugs =
none

= See Also =
none

= Links =
FreeSurfer, FsFast

= Methods Description =
??

= References =
??

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
