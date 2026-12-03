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
regdat2xfm - produces the MNI/Freesurfer compatible xfm which can be used for freesurfer

= Synopsis =
regdat2xfm srcvol targetvol regdat xfm

= Arguments =
== Positional Arguments ==
|| srcvol   || src volume (make sure that you use the explicit path to the file )||
|| targetvol || template volume (make sure that you use the explicit path to the file) ||
|| regdat || tkregister/tkregister2 produced register.dat file ||
 
= Outputs =
|| talairach.xfm || MNI/Freesurfer compatible linear RAS-to-RAS xform ||

= Description =


= Examples =

= Bugs =
None

= See Also =
[[tkregister]], [[tkregister2]]

= Links =
FreeSurfer, FsFast

= Methods Description =
{{{
N/A
}}}

= References =
None

= Reporting Bugs =
Report bugs to <freesurfer@nmr.mgh.harvard.edu>

= Author/s =
YasunariTosa
