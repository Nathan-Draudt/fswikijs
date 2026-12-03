#acl LcnGroup:read,write,delete,revert

[[QdecProject|top]]

== Introduction ==
This document describes the high-level design of the QDEC application.  

QDEC is a single-binary application, named 'qdec', to be included in the Freesurfer distribution.  QDEC is an acronym for Query, Design, Estimate, Contrast.  It is intended to aid researchers performing inter-subject / group averaging and inference on the morphometry data (cortical surface and volume) produced by the Freesurfer processing stream.  Prior to usage of qdec, all subcortical segmentation and surface reconstructions for all subjects in a study must be complete.  The 'recon-all' script performs that work, and is not the subject of this document.

The qdec binary is a GUI front-end to a 'statistics engine' (the mri_glmfit binary, included in Freesurfer, currently fills this role) intended to:

 1. select the subjects meeting the criteria under study
 2. generate the necessary input to the stats engine, which, for mris_glm, includes:
  1. a '''Design''' matrix (called '''X''' in the GLM equation) containing the explanatory variables,
  1. a parameter '''Estimate''' matrix (called '''A''' in the GLM equation), and
  1. the '''Contrast''' vector(s)
 3. generate and optionally display the output data and/or images

Without the aid of the qdec tool, a researcher has to manually perform the stats analysis, which, when using the mri_glmfit utility, requires an 'FSDG' file which specifies the X and A matrices for the group of subjects under study, and manually specify the contrast vector(s) for the hypothesis to test.  This can be quite tedious, and greatly slows down the "Test for an effect of factor X" research process.  This is, in fact, the procedure described in the [[FsTutorial/GroupAnalysis|'Group Analysis' tutorial]].  This has been superceded by [[FsTutorial/QdecGroupAnalysis|the QDEC tutorial]].
