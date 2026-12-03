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
mri_matrix_multiply - multiplies registration matrices

= Synopsis =
mri_matrix_multiply -im inputmatrixfile -om outputmatrixfile <<BR>>
mri_matrix_multiply -iim inputmatrixfile -om outputmatrixfile

= Arguments =
== Required Flagged Arguments ==
|| -im inputmatrixfile || input matrix file ||
||OR || ||
||-iim inputmatrixfile || input matrix file (invert before applying) ||
||-om outputmatrixfile || output matrix file ||

== Optional Flagged Arguments ==
||-v || verbose||

= Outputs =
||outputmatrixfile|| output matrix in .dat or .xfm format ||

= Description =
mri_matrix_multiplyinput and output files may be .dat or .xfm files

= Examples =
== Example 1 ==

== Example 2 ==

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
None

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
