Describe FreeSurferWiki/mkxsubjreg here.


mkxsubjreg - creates new registration matrix

Required Arguments
   --srcreg   srcreg.dat [[BR]]
   --targreg  targreg.dat [[BR]]

Optional Arguments
   --targsubj subjid : default is talairach  [[BR]]
   --xfm xfmrname    : xfm file name relative to transforms  [[BR]]
   --sd subjects_dir : default is env SUBJECTS_DIR  [[BR]]
   --fvol funcvol    : path to example functional volume [[BR]]
   --help  [[BR]]
   --version [[BR]]

Creates new registration matrix that maps from the functional 
volume of the source subject to the orig of the target subject
through the talairach transform.
