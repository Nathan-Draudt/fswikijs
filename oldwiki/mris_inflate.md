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
mris_inflate - inflate cortical surface.

= Synopsis =
mris_inflate [<options>] insurfacefile outsurfacefile

= Arguments =
== Positional Arguments ==
||insurfacefile || input surface file || ||
||outsurfacefile || output surface file || ||

== Required Flagged Arguments ==
None

== Optional Flagged Arguments ==
|| -n iterations || maximum # of iterations. default = 55.|| ||
|| -w n || write out a snapshot of the inflation every nth time step|| ||
|| -dist distcoeff || metric distortion/smoothness tradeoff || relative strength of the metric preserving term in the cost functional versus the smoothing term . default = 0.1|| ||

= Outputs =
||outsrufacefile || output surface file ||

= Description =

= Examples =

= Bugs =
None

= See Also =

= Links =
FreeSurfer, FsFast

= Methods Description =

= References =

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
