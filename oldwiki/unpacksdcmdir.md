## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

NOTE: unpacksdcmdir has been replaced with [http://surfer.nmr.mgh.harvard.edu/fswiki/dcmunpack dcmunpack]. unpacksdcmdir will NOT continue to work with DICOMS from the new XA Siemens platorm.


'''Index'''
<<TableOfContents>>


= Name =
unpacksdcmdir - a tool for unpacking siemens MR data

= Synopsis =

unpacksdcmdir -src <source> -targ <target> -scanonly <unpack.log>

= Arguments =
== Positional Arguments ==


== Required Flagged Arguments ==

|| -src <path> || location of the dicom files || detailed description (eg, help file information)  ||
|| -targ <path> || destination of the data or the unpack.log || detailed description (eg, help file information)  ||

== Optional Flagged Arguments ==
|| -scanonly <file> || saves a text file describing the MR sequences in the -src path ||detailed description (eg, help file information) ||
 
= Outputs =

= Description =
description

= Examples =
== Example 1 ==
unpacksdcmdir -src /space/archive/1/siemens/scan1/ -targ ./ -scanonly unpack.log

= Bugs =
None

= See Also =
[[othercommand1]], [[othercommand2]]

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
Unknown
