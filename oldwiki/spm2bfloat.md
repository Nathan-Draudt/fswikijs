## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

'''Index'''
[[TableOfContents]]


= Name =
spm2bfloat - converts SPM analyze format files to bfloat format

= Synopsis =
spm2bfloat <in-spm-stem> <out-bfloat-stem> <out-registerdat-path> <subjname>

= Arguments =
== Positional Arguments ==
|| <in-spm-stem> ||  filename for SPM input voume ||
|| <out-bfloat-stem> || filename for bfloat output volume ||
|| <out-registerdat-path> || path for register.dat file location ||
|| <subjname> || subject name filename for bfloat output volume ||


== Required Flagged Arguments ==
??

== Optional Flagged Arguments ==
??
 
= Outputs =
|| <out-bfloat-stem> || filename for bfloat output volume ||



= Description =

Use spm2bfloat to convert SPM analyze files to bfloat formated files. 

= Examples =
== Example 1 ==

spm2bfloat instem outstem $SUBJECTS_DIR/subjectA/register.dat subjectA

== Example 2 ==
??


= Bugs =
??

= See Also =
["mri_convert"]

= Links =
["SPM"]

= Methods Description =
NA

= References =
NA

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
BruceFischl
