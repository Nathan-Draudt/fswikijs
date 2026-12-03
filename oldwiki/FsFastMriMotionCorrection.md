## see CommandTemplate and dtrecon as exmaples
= mri_motion_correct =
{{{
mri_motion_correct can be used to combine two or more 3D anatomical images in COR format to a single volume
}}}
= Synopsis =
{{{
mri_motion_correct <outfile> <infile1> <infile2> [...]
}}}

= Positional Arguments =
{{{
argA
  description
}}}

= Outputs =
{{{     
../orig will be a ["COR"] volume averaged from the original 3D images.
}}}

= Example 1 =
{{{
mri_motion_correct ../orig 002 003
}}}


= See Also =
["minctrac"]

= Author =
Unk.

= Links =
FreeSurfer, FsFast

= References =
## For example: ["Belliveau1991"]
None

= Reporting Bugs =
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Methods Description =
{{{
mri_motion_correct is a minctracc wrapper for averaging ["COR"] volumes
}}}
= Category =
## For example: CategoryFreeSurferCommandVolumeConversion
Category``Stream``Function
