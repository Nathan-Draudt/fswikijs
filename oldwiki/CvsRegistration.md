= Combined Volumetric and Surface (CVS) Registration =

''author: Lilla Zollei''

== Introduction ==
We propose a novel method for the registration of volumetric images of the brain that optimizes the alignment of both cortical and subcortical structures. In order to achieve this, relevant geometrical information is extracted from a surface-based morph and diffused into the volume using the Navier operator of elasticity, resulting in a volumetric warp that aligns cortical folding patterns. This warp field is then refined with an intensity driven optical flow procedure that registers noncortical regions, while preserving the cortical alignment. The result is a combined volume and surface morph (CVS) that accurately registers both cortical and subcortical regions, establishing a single coordinate system suitable for the entire brain.

Input: two Freesurfer-processed subjects to be registered<<BR>>
Output: an .m3z file containing the nonlinear alignment parameters aligning subject 1 to subject 2

This is joint work by G. Postelnicu, L. Zollei and B. Fischl.

== Processing stages ==
Given a pair of subjects, one is the target-subject, the other is the moving-subject (registered to the target).
=== Stage 1 - Spherical registration ===
|| '''binary''' || '''input''' || '''description''' || '''output''' ||
|| mris_register || ?h.sphere || For each moving-subject hemi, do a sphere reg to the target-surface. Includes white and pial surfaces. || ?h.sphere.reg ||
|| mris_resample || ?h.annot, ?h.white, ?h.pial, ?h.sphere.reg || For each hemi, for each surface (pial and white), create new pial and white surfaces and annot files, resampled to match the target-surface. || ?h.resample.annot, ?h.resample.white, ?h.resample.pial ||
=== Stage 2 - Elastic morph ===
|| '''binary''' || '''input''' || '''description''' || '''output''' ||
|| perl script '''TBD''' || || Diffusing the solution from the spherical morph (stage 1) into the volumetric domain using an elastic constraint. || el_reg_to$target.tm3d ||
|| applyMorph || || Applies the .tm3d morph to the intensity volume (eg. norm.mgz). || el_warped.mgz ||
=== Stage 3 - Volumetric registration ===
|| '''binary''' || '''input''' || '''description''' || '''output''' ||
|| mri_nl_align || el_warped.mgz (moving-subject), norm.mgz (target-subject) || Non-rigid, intensity-based, volumetric registration of moving-subject to target-subject. || .m3z ||
|| createMorph || el_reg_to$target.tm3d, .m3z || Creates a single morph from a set of transformations (from stage 2 and stage3 .m3z).  Done so that any moving-subject volume in native space can be aligned with the target (in one step). || combined.tm3d ||
|| applyMorph || combined.tm3d, {vol}.mgz || Applies the combined.tm3d morph (from createMorph) to any volume (eg. norm.mgz, aseg.mgz). || cvs_warped_{vol}.mgz ||
