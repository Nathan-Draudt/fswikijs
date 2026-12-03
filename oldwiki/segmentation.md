== WM Segmentation (-<no>segmentation) ==

Attempts to separate white matter from everything else. The input is
mri/brain.mgz, and the output is mri/wm.mgz.  Uses intensity,
neighborhood, and smoothness constraints.  This is the volume that is
edited when manually fixing defects. Calls mri_segment,
mri_edit_wm_with_aseg, and mri_pretess. To keep previous edits, run
with -keep. If -noaseg is used, them mri_edit_wm_aseg is skipped.

=== Programs ===

 * [[mri_segment]]
 * [[mri_edit_wm_with_aseg]]
 * [[mri_pretess]]
