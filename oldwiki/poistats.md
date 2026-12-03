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
poistats - find optimal path in tensor volume

= Synopsis =
poistats -i <dtensorinstem> -o <outdir> -seeds <seedstem> -sample <samplestem> -nc <ncontrolpoints> -sigma <sigmasize> [<options>]


= Arguments =

== Required Flagged Arguments ==
|| -i dtensor || the tensor volume || Obtained from dtrecon ||
|| -o outdir || the output directory || ||
|| -seeds <seedstem> || the volume containing seed points || ||
|| -sample <samplestem> || the volume along which the path will be sampled || ||
|| -nc <ncontrolpoints> || ||| ||
|| -sigma <sigmasize> || || ||

== Optional Flagged Arguments ==
|| -m <maskstem> || brief description ||detailed description (eg, help file information) ||
|| -ns <nsamplepoints> || brief description ||detailed description (eg, help file information) ||
 
= Outputs =
|| density || path probability density ||
|| optimaldensity || probability density of optimal path ||
|| pathsamples.txt || values of sample volume along optimal path ||
|| pathprobabilities.txt || probability values along optimal path ||

= Description =
Poistats identifies paths between two regions within a tensor volume and isolates the optimal path.

= Examples =
== Example 1 ==
poistats -i dtensor -o poistats -seeds seedvol -nc 2 -sigma 10 -sample fa

The flags here refer to the stems of bfloat volumes.

== Example 2 ==
poistats -i dtensor -o poistats -seeds seedvol -seednums 4 -seednums 8 -nc 2 -sigma 10 -sample fa

This will search the seedvol volume and find voxels labelled 4 or 8 and find the optimal path between those.  

= Bugs =
Crashes matlab when a specified seednumber is missing from the seedvol volume.


= See Also =
["dtrecon"], ["dtreg"], ["diff-flirt"], ["sreg"]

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
DaveTuch
