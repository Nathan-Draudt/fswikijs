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


mkxsubjreg - Creates new registration matrix 


#  Synopsis 
Required Arguments
   --srcreg   srcreg.dat
   --targreg  targreg.dat

Optional Arguments
   --targsubj subjid : default is talairach
   --xfm xfmrname    : xfm file name relative to transforms
   --sd subjects_dir : default is env SUBJECTS_DIR
   --fvol funcvol    : path to example functional volume
   --help
   --version


Creates new registration matrix that maps from the functional 
volume of the source subject to the orig of the target subject
through the talairach transform



#  Examples 

#  Bugs 
None

#  See Also 
["othercommand1"], ["othercommand2"]

#  Links 
FreeSurfer, FsFast

#  Methods Description 
{{{
description
description
}}}

#  References 
["References/Lastname###"]

#  Reporting Bugs 
Report bugs to <analysis-bugs@nmr.mgh.harvard.edu>

#  Author/s 
JaneSmith
