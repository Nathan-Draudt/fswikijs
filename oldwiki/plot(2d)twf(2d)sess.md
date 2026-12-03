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
plot-twf-sess

= Synopsis =
plot-twf-sess

= Arguments =
== Basic Arguments (not needed with presets) ==
|| -dat datfile || (must exist in each run) ||
|| -xcol colno ||
|| -xlabel label ||
|| -ycol colno ||
|| -title title ||
 
|| -xmin xmin ||
|| -xmax xmax ||
|| -ymin ymin ||
|| -ymax ymax ||
 
|| -corner corner || <tr>, tl, bl, br ||


== Arguments for Preset Stuff ==
|| -funcstem stem || put before -mc and -meantwf (default: fmc) ||
|| -mc || set args to mc defaults ||
|| -meantwf || set args to mean twf defaults ||

== Session Arguments (Required) ==
|| -sf sessidfile ||
|| -df srchdirfile ||
|| -s  sessid ||
|| -d  srchdir ||
|| -cwd || use current directory as session directory ||

== Session Arguments (Optional) ==
|| -fsd fsd || default bold ||
|| -rlf runlistfile ||
|| -run runid <-run runid> ||

== Other Arguments (Optional) ==
|| -umask umask || set unix file permission mask
|| -version || print version and exit


 
= Outputs =


= Description =
description

= Examples =
== Example 1 ==
command foo -i f -o out

description

== Example 2 ==
command foo -i f -o out -f fvalue

description

= Bugs =
None

= See Also =
[[mc-sess]], [[othercommand2]]

= Links =
FreeSurfer, FsFast

= Methods Description =
{{{
description
description
}}}

= References =
[[References/Lastname###]]

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
JoshSnyder -- copied from command line usage
