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
mri_rigid_register

= Synopsis =
mri_rigid_register [<options>] srcvol targvol xfmfname

= Arguments =
== Positional Arguments ==
|| srcvol || input volume to be registered || ||
|| targvolu || volume to register to || ||
|| xfmfname || transform file name || ||
== Required Flagged Arguments ==
??

== Optional Flagged Arguments ==
|| -v || vox2vox transform || ||
 
= Outputs =
??

= Description =
Consider _not running with -v for vox2vox transform.  The default, coronal-ras-to-coronal-ras is fairly useful.

= Examples =
== Example 1 ==


== Example 2 ==


= Bugs =
None

= See Also =
[[othercommand1]], [[othercommand2]]

= Links =
FreeSurfer

= Methods Description =
{{{
??
}}}

= References =
[[References/Lastname###]]

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl

