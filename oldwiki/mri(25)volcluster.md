## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

= Name =
mri_volcluster - 1/2 sentence summary

= Synopsis =

mri_volcluster 

   --in      input volid 
   --in_type file format 
   --frame   frameno <0>
   --reg     register.dat

   --thmin   minthresh
   --thmax   maxthresh (default is infinity)
   --sign    <abs>, neg, pos
   --minsize    minimum volume (mm^3)
   --minsizevox minimum volume (voxels)
   --mindist distance threshold <0>
   --allowdiag  : define contiguity to include diagonal

   --mask      mask volid (same dim as input)
   --mask_type file format 
   --maskframe frameno <0> 
   --maskthresh  upper threshold 
   --masksign   <abs>, neg, pos 
   --maskinvert  
   --outmask      final binary mask
   --outmask_type file format 

   --sum file   : text summary file 

   --out      outupt volid 
   --out_type file format 

   --ocn      output cluster number volid 
   --ocn_type file format 

   --label   label file
   --nlabelcluster n : save nth cluster in label
   --labelbase  base : save all clusters under base-NNNN.label

   --synth   synthfunc (uniform,loguniform,gaussian)
   --help    : how to use this program 

= Positional Arguments =
|| [argA] || description ||

= Required Flagged Arguments =
|| -flag1 [arg1] || brief description || detailed description (eg, help file information) ||
|| -flag2 [arg2] || brief description || detailed description (eg, help file information) ||

= Optional Flagged Arguments =
|| -flag3 [arg3] || brief description ||detailed description (eg, help file information) ||
|| -flag4 [arg4] || brief description ||detailed description (eg, help file information) ||
 
= Outputs =
|| volume1 || description ||
|| volume2 || description ||

= Description =
description

= Examples =
== Example 1 ==
command foo -i f -o out

description

== Example 2 ==
command foo -i f -o out -f fvalue

description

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
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

= Author/s =
JaneSmith
