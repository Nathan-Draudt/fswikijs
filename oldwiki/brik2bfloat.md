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
brik2bfloat - convert [[AFNI]] brik volume to bfloat volume


= Synopsis =
brik2bfloat <brikfilestem> <outstem> <nskip>

= Arguments =
== Positional Arguments ==
|| <brikfilestem> || brik input stem||
|| <outstem> || bfloat output stem||
|| <nskip> || skip <nskip> blocks (16 blocks max)||

 
= Outputs =
|| <outstem>  || bfloat volume ||

= Description =
[[brik2bfloat]] converts [[AFNI]] brik volume to bfloat volume


= Examples =
== Example 1 ==
brik2bfloat avgatt_fico+orig sigco 1

= Bugs =
none

= See Also =
[[mri_convert]]

= Links =
[[AFNI]]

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
