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
spmregister-sess - ??

= Synopsis =
spmregister-sess ??

= Arguments =
== Required Flagged Arguments ==
|| -sf <sessidfile>  ||...||
||   -df <srchdirfile>|| ...||
||   -s  <sessid>      ||...||
||   -d  <srchdir>    || ...||
||   -fsd <dir>       || functional subdirectory (bold)||
||   -run <RRR>       || register to run RRR||
||   -fsvol <volid>   || FreeSurfer vol id (default is brain)||
||   -regfile <file>  || Save reg as file instead of register.dat||
||   -umask <umask>   || set unix file permission mask||
||   -version       || print version and exit||

== Optional Flagged Arguments ==
??
 
= Outputs =
|| <??> || ?? ||

= Description =
spmregister-sess works in two stages. It registers the FreeSurfer
anat to a T1 template and then registers the func to a T2* template,
then concatenates the registrations. This has the advantage of not
requiring a same-session anatomical.

= Examples =
== Example 1 ==
??

== Example 2 ==
??

= Bugs =
??

= See Also =
[[othercommand1]], [[othercommand2]]

= Links =
FreeSurfer, FsFast

= Methods Description =
{{{
??
}}}

= References =
[[References/Lastname###]]

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
DougGreve
