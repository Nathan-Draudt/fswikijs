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
mris2rgb - convert a sequence of MR surface reconstructions to SGI rgb files 

= Synopsis =
mris2rgb  [<options>]  insurf... outdir


= Arguments =
== Positional Arguments ==
|| insurf || input surface     ||
|| outdir || output directory  ||

== Required Flagged Arguments ==
none

== Optional Flagged Arguments ==
|| -b      || output both medial and lateral views          ||
|| -c cslope || change the color slope (default = 5) ||
|| -medial || output a medial view only                     ||
|| -tiff   || output a TIFF file rather than SGI rgb        ||

= Outputs =
|| outdir/*.rgb || MR surface reconstructions in SGI rgb format ||

= Description =
??

= Examples =
??

= Bugs =
none

= See Also =
[[othercommand1]], [[othercommand2]]

= Links =
FreeSurfer

= Methods Description =
{{{
N/A
}}}

= References =
none

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
