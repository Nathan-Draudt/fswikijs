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
 mris_spherical_average - This program will add a template into an average surface.

= Synopsis =
 mris_spherical_average [option] <which> <fname> <hemi> <spherical surf> <subject 1> ... <output>

= Arguments =
== Positional Arguments ==
|| which || One of: coords, label, vals, curv, annotation, area ||    ||
|| fname  || Filename  ||   ||
|| hemi  || Brain hemisphere (r-right, l-left)  ||   ||
|| spherical surf  ||   ||   ||
|| subject 1  ||   ||   ||
|| output  ||   ||   ||

== Required Flagged Arguments ==
|| -flag1 arg1 || brief description ||   ||
|| -flag2 arg2 || brief description ||   ||

== Optional Flagged Arguments ==
|| -s <cond #>   ||  generate summary statistics and write them into sigavg<cond #>-<hemi>.w and  sigvar<cond #>-<hemi>.w. ||  ||
 
= Outputs =
|| ?? || description ||
|| ?? || description ||

= Description =
This program will add a template into an average surface.

= Examples =
== Example 1 ==
Command:

description

== Example 2 ==
Command:

description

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
