## Note: This page was created with the CommandTemplate
##
## If you're modifying this page please take a look at the
## latest version of CommandTemplate to ensure that you're
## using the latest version of the CommandTemplate
##
## See HelpOnCommandTemplate for description of formatting

= Name =
mri_vol2surf - assigns values from a volume to each surface vertex

= Synopsis =
mri_vol2surf 

= Required Flagged Arguments =
||--src||input volume path||
||--src_type||input volume format||
||--srcreg||source registration||
||--float2int||float-to-int conversion method (<round>, tkregister )||
||--fixtkreg||make make registration matrix round-compatible||
||--fwhm fwhm||smooth input volume (mm)||

||--trgsubject||target subject (if different than reg)||
||--hemi||hemisphere (lh or rh)||
||--surf||target surface (white)||

'''Options for use with --trgsubject'''
||--surfreg||surface registration (sphere.reg)||
||--icoorder||order of icosahedron when trgsubject=ico||

'''Options for projecting along the surface normal'''
||--projfrac frac||(0->1)fractional projection along normal||
||--projdist mmdist||distance projection along normal||

'''Options for output'''
||--out||output path||
||--out_type||output format||
||--frame||save only nth frame (with paint format)||
||--noreshape||do not save output as multiple 'slices'||
||--rf R||integer reshaping factor, save as R 'slices'||
||--srchit||volume to store the number of hits at each vox||
||--srchit_type||source hit volume format||
||--nvox nvoxfile||write number of voxels intersecting surface||

'''Other Options'''
||--srcsynth seed||synthesize source volume||
||--seedfile fname||save synth seed to fname||
||--help||print out information on how to use this program||
||--version||print out version and exit||

= Outputs =
|| volume1 || description ||
|| volume2 || description ||

= Description =
description

= Examples =
== Example 1 ==
mri_vol2surf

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
