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
paint-sess

= Synopsis =
paint-sess -analysis analysisname -contrast contrastname -map mapname -offset n -sf sessid 

= Arguments =

== Required Flagged Arguments ==
=== General ===
||-analysis analysisname||session-level functional analysis name||
||-contrast contrastname||contrast name||
||-sf sessid ||  ||
=== For Group Analysis ===
|| -subject subjectname || name of subject on which to paint (with group data) ||
|| -space spacename || space from which to paint (native, tal, sph)||
|| -isxavg   method || fixed or random (with group data)||

== Optional Flagged Arguments ==
|| -map      mapname || <sig>, minsig, iminsig, t||
|| -offset   n || 0-based image offset||
||-spacedir spacedir || get data from spacedir||
||-hemi     hemisphere  ||with sph space <lh rh>||
|| -surf     surface   ||surface on which to paint (white)||
||-umask umask  ||set unix file permission mask||
||-scriptonly  || do not run, just generate a script||
||-version       ||print version and exit||
|| -df srchdirfile ...|| ||
|| -d  srchdir     ...|| ||

= Outputs =
|| overlay.w || overlay file ||

= Description =
??

= Examples =
== Example 1 ==

= Bugs =
none

= See Also =

= Links =
FreeSurfer, FsFast

= Methods Description =

= References =

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
DougGreve
