## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

[[Navigation(children)]]
'''Index'''
[[TableOfContents]]


= Name =
qballrecon - convert raw data volume to ODF volume

= Synopsis =
qballrecon -i <instem> -o <outdir> -g <gradientfile> [options]

= Arguments =
== Required Flagged Arguments ==
||-mask <m> ||mask background w/ sensitivity parameter <m> where m ranges from -1 to 1 ||m = 0 is recommended, m > 0 is more inclusive, m < 0 is less inclusive ||

||-s <degrees>||width of ODF smoothing kernel in degrees||default = 8||

||-fastest <dim>||fastest dimension ||options: [auto], averages, directions||

 
= Outputs =
||odf||orientation distribution function||
||gfa||generalized fractional anisotropy||
||lowb||volume with no diffusion weighting||
||avgdwi||global avgerage of dwi's||

= Description =

= Examples =
== Example 1 ==
qballrecon -i data/f -o maps


== Example 2 ==
qballrecon -i data/f -o maps -s 9 -mask 0 -g gradients.txt

= Bugs =
None

= See Also =
["othercommand1"], ["othercommand2"]

= Links =
FreeSurfer, FsFast

= Methods Description =
{{{
description
description
}}}

= References =
["References/Lastname###"]

= Reporting Bugs =
Report bugs to <freediffusion-support@nmr.mgh.harvard.edu>

= Author/s =
DavidTuch
