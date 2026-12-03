[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/morphAndRecon previous]

== Creating the Final Surfaces ==

This step creates the final left and right hemisphere cortical surfaces. The surfaces representing the gray/white boundary are called lh.white and rh.white, and the surfaces representing the gray/CSF boundary are called lh.pial and rh.pial. The white and pial surfaces are used to estimate the cortical thickness at all locations on the cortical surface. The thickness estimates are stored in a curv files called lh.thickness and rh.thickness. 

=== Final Surfaces ===

The make_final_surfaces_subject command is used to generate the final surfaces.  The usage is:

''make_final_surfaces_subject $SUBJ_ID''

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.white ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.pial ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.thickness ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.white ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.pial ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.thickness ||

Right hemisphere white surface:

attachment:rhwhite.jpg

Right hemisphere pial surface:

attachment:rhpial.jpg

=== Spherical Morphometry ===

This process creates the spherical left and right hemisphere cortical surfaces and then registers them with an average spherical cortical surface representation.  The morph_subject command is used for this process; the usage is:

''morph_subject $SUBJ_ID''

The morph_subject program goes through the following steps:

 * '''Sphere Right/Left Hemisphere Surfaces:''' inflates right/left hemispheres to spheres and minimizes metric distortion

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.sphere ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.sphere ||


 * '''Register Right/Left Hemisphere Surfaces:''' registers right/left spherical surfaces with surface-based atlas

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.sphere.reg ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.sphere.reg ||

Right hemisphere mapped to a spherical surface overlaid with rh.curv curvature information:

attachment:rhsphere.jpg

=== Image Flattening ===

The cutting and flattening process is optional and provides the user with flattened images of the whole brain or select parts (e.g. occipital lobe) of the brain.  Relaxation cuts are made manually using tksurfer before flattening the surface. 

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.*.patch.flat ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.*.patch.flat ||

[wiki:Self:fsTutorial/FinalSurfEx Exercise A: View the final surfaces with TkMedit and TkSurfer]
