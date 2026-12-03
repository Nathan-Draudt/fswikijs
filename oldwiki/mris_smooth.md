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
mris_smooth  -  Smooths the tessellation of a cortical surface

= Synopsis =
mris_smooth [options] <input surface> <output surface>

= Arguments =
== Positional Arguments ==
|| input surface ||  ||    ||
|| output surface ||   ||  ||

== Required Flagged Arguments ==
|| -a <avgs> || specify # of curvature averaging iterations (def=10)  ||   ||
|| -n <niter> || specify # of smoothing iterations (def=10) ||   ||

== Optional Flagged Arguments ==
|| -flag3 ?? || brief description ||  ||
|| -flag4 ?? || brief description ||  ||
 
= Outputs =
|| ?? || description ||
|| ??|| description ||

= Description =
This program smooths the tessellation of a cortical surface and
write out the first and second order properties after smoothing
to the files $hemi.curv (mean curvature) and $hemi.area (area).


= Examples =
== Example 1 ==
Command:

Description:

== Example 2 ==
Command:

Description:

= Bugs =
None

= See Also =
[[othercommand1]], [[othercommand2]]

= Links =
FreeSurfer, FsFast

= Methods Description =
{{{
N/A
}}}

= References =
[[References/Lastname###]]

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
DougGreve, BruceFischl
