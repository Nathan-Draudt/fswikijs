[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/previousPage previous]

== Cortical Reconstruction at a Glance ==

|| '''Step''' || '''Input Files''' || '''Command''' || '''Output Files''' ||
|| Data conversion || MRI data in native scanner format || mri_convert || mri/orig ||
|| Motion correction || multiple acquisitions in mri/orig || mri_motion_correct || mri/orig ||
|| Normalize intensity || mri/orig || segment_subject || mri/T1 ||
|| Skull stripping || mri/T1 || segment_subject || mri/brain ||
|| White matter segmentation || mri/brain || segment_subject || mri/wm ||
|| Cutting planes/Filling|| mri/wm || inflate_subject || mri/filled ||
|| Tessellate || mri/filled || inflate_subject || surf/?h.orig ||
|| Smooth || surf/?h.orig || inflate_subject || surf/?h.smoothwm, surf/?h.curv, surf/?h.sulc, surf/?h.inflated ||
|| Inflate || surf/?h.smoothwm || inflate_subject || surf/?h.inflated ||
|| Manually edit defects || mri/wm || tkmedit, inflate_subject || mri/wm ||
|| Fix topology || surf/?h.orig || fix_subject || surf/?h.orig ||
