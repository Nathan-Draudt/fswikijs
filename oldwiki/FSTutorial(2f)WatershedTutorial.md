== Fixing Bad Skull Stripping Output ==

Occasionally, you may notice that the skull stripping has either removed more than just the skull, causing part of the brain to be removed as well, or too little, leaving behind portions of the skull.  Both of these problems need to be corrected manually before continuing to the next step.  

First, we will open the output volume from the skull stripping step (brain.mgz) and the original T1 volume (T1.mgz) simultaneously:

tkmedit 091_test/ brain.mgz -aux T1.mgz

Switch back and forth between the two volumes a few times with Alt-c, and use the arrow keys to view different slices.  You will notice that a large part of the cerebellum has been stripped away along with the skull.  We will look at two ways to fix this problem.

==== Manual Editing ====

Tools -> Configure Volume brush
Mode -> Clone
Clone source -> aux. volume

Click "Edit Voxels" button in toolbar

Alt-c to cycle between two volues, find place on image where cerebellum is missing, use middle button to paint in cerebellum from aux. volume
Repeat for other slices

==== Adjusting Watershed Parameters ====

====== Part of brain is missing ======

mri_watershed
default watershed height = 25

cd 001_test/mri
mri_watershed -h 35 T1.mgz brain.mgz

If part of brain is missing, make # > 

input: pre-stripped volume 
output: stripped volume

====== Part of skull remains ======

cd 144_test/mri
mri_watershed -h ?? T1.mgz brain.mgz

If part of skull remains, make # < 25

input: pre-stripped volume 
output: stripped volume
open/view with -aux T1   (to look in T1 directory)

Note: if you create a new volume in this step, you need to do wm segmentation again.

==== Manual Edits Tutorial ====

tkmedit 008_test wm.mgz -aux brain.mgz
set SUBJECTS_DIR to current dir.

tksurfer 008_test lh inflated
tksurfer <subj ID> <hemisphere> <surface>

left click -> save point icon (floppy disk) -> load point into tkmedit
(can also do in other direction)

circular brush icon 
brush size ~4
middle button - fill in voxels

~9 slices

draw -> reinflate surface -> look at it again

spin inflated volume with circular arrows buttons

deg. tells how many degrees to spin the inflated volume each time

want surface to be completely smooth and continuous: no handles, holes, tunnels, or dimples.  If you don't fix the topological defects, then the automatic topology fixer won't work.  

tkmedit File -> load main surface
browse -> load rh orig surface

red line = pial surface (along edge of cortex)
green line goes around wm volume

===== fill in ventricles =====

tkmedit 111_test wm.mgz -aux brain.mgz

ignore warnings/ any INFO: complaints 

notice pieces of skull around eye socket that were not removed in the skull stripping step

go back to wm volume in tkmedit

right button removes voxels
do it one hemisphere at a time

file -> load main surface
lh.orig in surf directory -> green line

up/down arrows to cycle through slices

coronal view

surfer -> view -> configure brightness slider

notice little handle in temporal lobe

caused by temporal lobe pieces that got detached and then reattached later.

leave pro??? alone

shift bar + center button filles enclosed region

tunnel defect

tkmedit -> undo or Ctrl-z to undo last change

click house to get back to original view

tksurfer rh inflated

load ???main surfer -> rh.orig

remove voxels that aren't part of wm

remove voxels from frontal lobe, connect island ???

boxes with corners touching doesn't count as connecting voxels.  Must share a side.

===== ======




