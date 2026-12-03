## See HelpOnCommandTemplate for description of formatting
##
## Note: If you are modifying this page please refer to the
## CommandTemplate page and confirm that this page has the latest
## CommandTemplate formatting

<<Navigation(children)>>
'''Index'''
<<TableOfContents>>

= Name =
inorm-sess - intensity normalize data

= Synopsis =
inorm-sess -s sessid  -d srchdir  [<options>] <<BR>>
inorm-sess -sf sessidfile -df srchdirfile  [<options>]

= Arguments =
== Positional Arguments ==
none

== Required Flagged Arguments ==
|| -s sessid or -sf sessidfile   || description ||
|| -d srchdir or -df srchdirfile || description ||

== Optional Flagged Arguments ==
|| -thresh threshold || fraction of global mean to separate brain and air ||
|| -motioncor          || inorm the motion corrected volumes ||
|| -funcstem stem    || stem of functional volume (default: f or fmc) ||
|| -rlf runlistfile  || ||
|| -umask umask      || set unix file permission mask to [umask] ||
|| -version            || print version and exit ||

= Outputs =
|| volume1 || description ||

= Description =
description

= Examples =
== Example 1 ==
??

== Example 2 ==
??

= Bugs =
none

= See Also =
[[spatialsmooth-sess]]

= Links =
FsFast

= Methods Description =
{{{
??
}}}

= References =
References/NameYear

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
DougGreve
