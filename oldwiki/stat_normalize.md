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

stat_normalize - converts a sequence of volume-based statistics in Talairach space

= Synopsis =

stat_normalize [options] <input sv prefix> <output sv prefix>


= Arguments =
== Positional Arguments ==
|| <input sv prefix> || input volume name ||
|| <output sv prefix> || output volume name ||

== Required Flagged Arguments ==
none

== Optional Flagged Arguments ==
|| -r <resolution> || set output resolution (def=8mm) ||
|| -f <field of view> || set output field of view (def=256) ||
|| -S <hemisphere> <surface> || average in spherical coordinates ||
|| -x xfmfile || use subjid/mri/transforms/xfmfile instead of ||
|| -i || fix xfm for non-zero center of orig volume ||
|| -c float2int || <tkregister>, round ||

= Outputs =
|| <output sv volume> ||


= Description =
??

= Examples =

??

= Bugs =
??

= See Also =
??

= Links =
FreeSurfer, FsFast

= Methods Description =
NA

= References =
??

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
