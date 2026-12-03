'''Index''' <<TableOfContents>>

= Name =
mri_warp_convert

= Description =
This program converts non-linear deformation fields between different file formats. Some formats may require you to pass an image if the geometry information is missing from the transform file.

The deformation field vector (width x height x depth x nframes) is indexed by atlas CRS with one frame for each dimension. The data interpretation at each voxel is one of the following:
||'''Data Interpretation''' || '''Voxel Value''' ||
||abs-crs || absolute CRS in image voxel space ||
||disp-crs || displacement CRS, delta = image CRS - atlas CRS ||
||abs-ras || absolute RAS in image RAS space ||
||disp-ras || displacement RAS, delta = image RAS - atlas RAS ||
||disp-lps || displacement LPS, delta = image LPS - atlas LPS ||

Notes: 'image' refers to the source (moving) volume; 'atlas' refers to the target (fixed) volume.

= Synopsis =
mri_warp_convert <input-type> <output-type> [options]

= Arguments =
== Required Flagged Arguments ==
=== Exactly one input is required ===
||'''Flag''' ||'''Description''' ||
||--infswarp <in.{m3z,mgz,nii.gz}> ||input [[#Freesurfer 3D Morph|Freesurfer 3D morph]], supporting m3z (deprecated), mgz, and nifti with intent code NIFTI_INTENT_DISPVECT||
||--infsl <in.nii.gz> ||input FSL warp (recommend to use with --insrcgeom), data interpretation is displacement in FSL RAS (the implementation is not fully tested) ||
||--inspm <y_rinput.nii> ||input SPM warp (use with --insrcgeom). Use --in-interp <> to specify the data interpretation, which is either abs-ras (default) or abs-crs. ||
||--inlps, --initk <in.nii.gz> ||input LPS-to-LPS displacement field (disp-lps) (e.g. ITK, ANTs) ||
||--inras <in.nii.gz> ||input RAS-to-RAS displacement field (disp-ras) (e.g. NiftyReg) ||
||--invox <in.mgz> ||input displacement field in source-voxel space (the implementation is not fully tested) ||


=== Exactly one output is required ===
||'''Flag''' ||'''Description''' ||
||--outfswarp <out.{m3z,mgz,nii.gz}> ||output [[#Freesurfer 3D Morph|Freesurfer 3D morph]], supporting m3z (deprecated), mgz, and nifti with intent code NIFTI_INTENT_DISPVECT||
||--outlps, --outitk <out.nii.gz> ||output LPS-to-LPS displacement field (disp-lps) (e.g. ITK, ANTs), Nifti with intent code NIFTI_INTENT_VECTOR ||
||--outras <out.nii.gz> ||output RAS-to-RAS displacement field (disp-ras) (e.g. NiftyReg), Nifti with intent code NIFTI_INTENT_VECTOR ||
||--outvox <out.mgz> ||output displacement field in source-voxel space (the implementation is not fully tested) ||


== Optional Flagged Arguments ==
||'''Flag''' ||'''Description''' ||
||-g, --insrcgeom <geom.mgz> ||specify volume geometry of the input to the warp space, i.e., srcgeom shares an RAS space with the warp volume. Usually this is identical to the geom of the warp volume itself (if the warp input is in a format that has such info). This also allows the input to the warp to have a different geometry than the warp itself, though this is probably better handled with -lta1. ||
||-d, --downsample ||downsample output Freesurfer 3D morph to spacing of 2. ||
||-lta1 LTA (or -lta1-inv) ||create composite morph for warping a source image -> LTA1 -> GCAM -> LTA2 -> atlas/destination image ||
||-lta2 LTA (or -lta2-inv) ||create composite morph for warping a source image -> LTA1 -> GCAM -> LTA2 -> atlas/destination image ||
||--in-interp <in-interp> ||only works with '--spm <>', specify input SPM warp data interpretation: abs-crs or abs-ras (default is abs-ras). ||
||--out-interp <out-interp> ||only works with '--outfswarp <>', specify output Freesurfer MGZ 3D morph data interpretation: abs-crs, disp-crs, abs-ras, or disp-ras (default is abs-crs). ||
||--vg-thresh <vgthresh> ||specify threshold for testing diffs in volume geom ||


= Examples =
== Example 1 ==
Convert warp from FSL to FreeSurfer:

{{{
mri_warp_convert --infsl fsl.nii.gz --outfswarp out.mgz --insrcgeom src.nii.gz
}}}
== Example 2 ==
Convert warp from ITK (e.g. ANTs) to FreeSurfer:

{{{
mri_warp_convert --initk itk.nii.gz --outfswarp out.mgz --insrcgeom src.nii.gz
}}}
== Example 3 ==
Convert ANTS antsRegistrationSyN.sh or antsRegistrationSyNQuick.sh output to FreeSurfer:

{{{
antsRegistrationSyNQuick.sh -d 3 -m mov.mgz -f targ.mgz -o reg.
}}}
{{{
ConvertTransformFile 3 ants.reg0GenericAffine.mat ants.reg0GenericAffine.txt --hm --ras
}}}
{{{
lta_convert --src mov.mgz --trg targ.mgz --inniftyreg ants.reg0GenericAffine.txt --outlta ants.reg0GenericAffine.lta
}}}
{{{
mri_warp_convert --lta1-inv ants.reg0GenericAffine.lta --initk ants.reg1Warp.nii.gz --outfswarp out.mgz --insrcgeom targ.mgz
}}}
Note that the insrcgeom is the target, not the mov; this is needed to work with --lta1-inv.

== Example 4 ==
Convert warp from FreeSurfer to ITK (e.g. ANTs):

{{{
mri_warp_convert --infswarp in.mgz --outitk out.nii.gz
}}}

= Freesurfer 3D Morph =
Freesurfer supports 3D morph in both M3Z and MGZ file formats. The M3Z is deprecated. The following describes the Freesurfer MGZ 3D morph format.

The Freesurfer MGZ 3D morph supporting four data interpretations follows the Freesurfer MGZ file format with intent MGZ_INTENT_WARPMAP and specific TAG attributes.
=== TAG Attributes ===
||'''TAG''' ||'''Comment''' ||
||TAG_GCAMORPH_GEOM ||gcamorph image (source), geom gcamorph atlas (target) geom ||
||TAG_GCAMORPH_GEOM_PLUSSHEAR ||gcamorph image (source) geom with shears, gcamorph atlas (target) geom with shears ||
||TAG_GCAMORPH_META || 1. WARPFIELD_DTFMT_ABS_CRS, WARPFIELD_DTFMT_DISP_CRS, WARPFIELD_DTFMT_ABS_RAS, or WARPFIELD_DTFMT_DISP_RAS 2. spacing (int) 3. exp_k (double) ||
||TAG_GCAMORPH_LABELS || gcamorph label data ||
||TAG_GCAMORPH_AFFINE || gcamorph m_affine matrix ||

=== Data Interpretations ===
The data interpretation is encoded in the TAG attribute TAG_GCAMORPH_META.
||WARPFIELD_DTFMT_ABS_CRS   || absolute image CRS ||
||WARPFIELD_DTFMT_DISP_CRS  || displacement CRS, delta = image CRS - atlas CRS ||
||WARPFIELD_DTFMT_ABS_RAS   || absolute image RAS ||
||WARPFIELD_DTFMT_DISP_RAS  || displacement RAS, delta = image RAS - atlas RAS ||

=== Deformation Field Vector ===
The deformation field vector (width x height x depth x nframes) is indexed by atlas CRS:
 * frame 0 : image voxel ABS coordinate C, voxel DISP coordinate C, image RAS ABS coordinate X, or RAS DISP coordinate X
 * frame 1 : image voxel ABS coordinate R, voxel DISP coordinate R, image RAS ABS coordinate Y, or RAS DISP coordinate Y
 * frame 2 : image voxel ABS coordinate S, voxel DISP coordinate S, image RAS ABS coordinate Z, or RAS DISP coordinate Z

=== Nifti Conversion ===
The Freesurfer 3D morph can be output as Nifti with intent code NIFTI_INTENT_DISPVECT (1006).

NIFTI_INTENT_DISPVECT has shape [5, c, r, s, 1, 3], and the displacement field vector is in RAS space (disp-ras). TAG attributes are output as Nifti Freesurfer header extension. Freesurfer reads the 5th dimensions as extra frames in its MRI struct.

= See Also =
[[lta_convert]] (convert between different linear transform formats)

[[mri_concatenate_lta]] (concatenate or invert LTA transforms)

[[mri_concatenate_gcam]] (concatenate or invert warp fields)

[[mri_convert]] -at or -ait (apply transforms to an image)

= Reporting Bugs =
Report bugs to < analysis-bugs@nmr.mgh.harvard.edu >
