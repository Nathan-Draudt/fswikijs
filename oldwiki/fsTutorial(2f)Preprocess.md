[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/previousPage previous]

== Preprocessing ==

The preprocessing steps prepare the 3-D MRI data for generation of a surface.  This process should only be run once for each subject.

=== Spatial Normalization (Talairach) ===

[wiki:Self:fsTutorial/Talairach Exercise A: Fixing bad output from the Talairach registration]

=== Intensity Normalization ===

The intensity normalization procedure removes variations in intensity that result from magnetic susceptibility artifacts and RF-field inhomogeneities.  The output files written by the normalization procedure are: 

images: $SUBJECTS_DIR/$SUBJ_ID/mri/T1/COR-### 

[wiki:Self:fsTutorial/ControlPoints Exercise B: Using control points for intensity normalization]

=== Skull Stripping ===

The skull is automatically stripped off the 3D anatomical data set by using a hybrid method that combines watershed algorithms and deformable surface models.  The method first inflates a stiff deformable spherical template from a starting position in the white matter.  The surface expands outward from this starting position, until it settles exactly at the outer edge of the brain.  The outer brain surface is then used to strip the skull and other non-brain tissue from the T1 volume.

The output files written by this procedure are:

shrinksurface: $SUBJECTS_DIR/$name/bem/brain.tri [[BR]]
images: $SUBJECTS_DIR/$name/mri/brain/COR-###

[wiki:Self:fsTutorial/SkullStripTutorial Exercise C: Fixing bad output from skull stripping]

=== Segmentation ===

The white matter segmentation uses intensity information as well as geometric information to segment the white matter voxels.  The segmentation is accomplished with the segment_subject program.  The output files written by this procedure are:

images: $SUBJECTS_DIR/$name/mri/wm/COR-###

The usage for the segment_subject program is:

"segment_subject <$SUBJ_ID>"

'''Exercise D: View each of the volumes produced in Stage 1 with [wiki:Self:fsTutorial/tools TkMedit]'''
 
