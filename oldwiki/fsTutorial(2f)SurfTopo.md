[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/previousPage previous]

== Refining and Correcting Surface Topology ==

If you wish to proceed with inter-subject averaging and morphometric studies, flatten cortical patches, or register the cortical surface, you will need to manually correct any topology defects and reinflate the surfaces until they are topologically equivalent to a sphere.  In other words, there cannot be any holes or handles in the cortical surface that would prevent the hemisphere from looking like a smooth sphere if its surface were inflated. 

=== Recognizing and Fixing Topological Defects ===

The initial estimation of the cortical surface usually has some topological defects. There are two main causes of topological defects: 

 * Segmentation errors (i.e. a white matter voxel is incorrectly classified as non-white or vice-versa)
 * Non-cortical anatomic structures (e.g. fornix, basal ganglia, ventricles)

[wiki:Self:fsTutorial/FixingDefects Exercise A: Recognizing and fixing Topological Defects with TkMedit and TkSurfer]

=== Correcting Pial Surfaces ===

[wiki:Self:fsTutorial/PialEdits Exercise B: Correcting Pial Surfaces]

=== Automatic topology defect correction ===

Once the surface is free of large anatomically derived defects, the automated topology fixer can be used to remove smaller topological defects.  On occasion, you may find that the topology fixer seems to fail in regions quite a distance from the area of your edits.  The reason for this is that the topology correction procedure assumes that a defect is small relative to the "correct" topology of the surface.  If this is not the case, either because there is one large defect or a number of smaller ones close to one another, then the topology correction may result in a local geometric inaccuracy in the surface. 

The time complexity of the topology correction goes as the square of the convex hull of the largest defect, so it can take quite long if there are large defects, and be quite rapid if not.

The fix_subject program is used for automatic topology correction.  The usage is:

''fix_subject $SUBJ_ID''

The topology fixer goes through the following steps and outputs the following files:

'''Quick sphere RH/LH surface:''' topologically defective right and left hemisphere surfaces are inflated to spheres

The output files written by this procedure are: 

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.qsphere ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.qsphere ||

'''Fix topology RH/LH surface:''' automatic topology fixing of the right and left hemispheres

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.orig ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.defect_status ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.defect_labels ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.orig ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.dect_status ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/l.defect_labels ||

'''Resmooth RH/LH white matter:''' smooths rh.orig and lh.orig surfaces

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.smoothwm ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.curv ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.sulc ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.area ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.smoothwm ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.curv ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.sulc ||
|| curv || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.area ||

'''Reinflate RH/LH white matter:''' inflates rh.orig and lh.orig surface

The output files written by this procedure are:

|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/rh.inflated ||
|| surface || $SUBJECTS_DIR/$SUBJ_ID/surf/lh.inflated ||
