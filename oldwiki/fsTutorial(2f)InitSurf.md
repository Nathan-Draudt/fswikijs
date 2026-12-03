[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/previousPage previous]

== Creating the Initial Surfaces ==

The initial surface is created through a series of steps to cut, fill, tessellate, smooth, and inflate.  Once this surface is complete, it can be visually inspected for errors.  Those errors are then fixed either manually or automatically, and the surface creation is run again.  The inflate_surface command is used to run all of these steps.  The usage for inflate_surface is:

''inflate_subject $SUBJ_ID''

=== Cut ===

The cutting step separates the left hemisphere (lh) from the right hemisphere (rh).  The cutting planes are automatically found in order to both separate the hemispheres and prevent the brain stem from being included as cortical surface. 

=== Fill ===

The white matter voxels for each cortical hemisphere are estimated with a region-growing method, starting from a seed point in the white matter of each hemisphere.  The end result is a solid block of voxels without any internal holes or non-connected voxels.  Right hemisphere voxels are assigned a value of 80 (gray).  Left hemisphere voxels are assigned a value of 255 (white).

The output files written by this procedure are:

images: $SUBJECTS_DIR/$SUBJ_ID/mri/filled/COR-###

=== Tessellate ===

The Tessellate White Matter step connects the surfaces of the filled white matter voxels into a continuous surface.  The boundary between filled and unfilled 1 x 1 x 1 mm voxels is tessellated to generate a surface that typically consists of about 150,000 vertices for each hemisphere. 

The output files written by this procedure are:

surface: $SUBJECTS_DIR/$name/surf/rh.orig [[BR]]
surface: $SUBJECTS_DIR/$name/surf/lh.orig

=== Smooth ===

The reconstructed white matter surface of the right hemisphere (rh.orig) is smoothed.  The orig surface is smoothed using a deformable template algorithm.  The algorithm works by moving each vertex according to the vector sum of a curvature-minimizing force and an MRI force that prevents each vertex from penetrating the white matter.  An initial estimate of the mean curvature is computed from the smooth surface.

The output files written by this procedure are:

surface: $SUBJECTS_DIR/$name/surf/rh.smoothwm [[BR]]
curv: $SUBJECTS_DIR/$name/surf/rh.curv

The left hemisphere surface and curvature are then calculated in the same way.

=== Inflate ===

This step inflates the right hemisphere surface (rh.smoothwm) while attempting to minimize metric distortion.

The output file written by this procedure is:

surface: $SUBJECTS_DIR/$SUBJ_ID/surf/rh.inflated

The left hemisphere is then inflated in the same way.  

If you make any changes to the white matter volume (e.g., when manually correcting bad output) and you then wish to create one hemispherical surface only, you must first run mri_fill before inflating the individual hemisphere, otherwise no changes will be used.  The program regenerates the filled volume from the wm, and it is the wm that is edited. Since  inflate_subject-?h doesn't rerun mri_fill (it is done in inflate_subject before calling the -lh and rh), it must be run manually.  For example, if you edited the wm volume and want to reinflate the left hemisphere, you would run the following commands:

{{{
mri_fill $SUBJ_ID
inflate_subject-lh $SUBJ_ID
}}}

[wiki:Self:fsTutorial/VisualizeInitialSurface Exercise F: Visualizing the initial surface]
