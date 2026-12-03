## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

= Name =
mri_volsynth - Synthesizes a volume with the given geometry and pdf.

= Synopsis =
mri_volsynth 

   --vol volid <fmt> : output volume path id and format

 Get geometry from template
   --temp templateid <fmt>
   --nframes nframes : override template

Specify geometry explicitly 
   --dim nc nr ns nf  (required)
   --res dc dr ds df 
   --cdircos x y z 
   --rdircos x y z  
   --sdircos x y z 
   --c_ras   c_r c_a c_s 

 Value distribution flags
   --seed seed (default is time-based auto)
   --seedfile fname : write seed value to this file
   --pdf pdfname : <gaussian>, uniform, const, delta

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
== Example ==
mri_volsynth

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
