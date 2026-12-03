#acl WikiUserGroup:admin,read,write,delete,revert

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Allison-Stevens--To-Do.aspx
----
<<BR>>
<<BR>>

= FreeSurfer Detective Work: =
== Course Material ==
 *diffusion tutorial
 *functional tutorial
 *longitudinal tutorial
 *Before and After edited recon

== Documenting the undocumented ==
 *create a README-MANIFEST.txt file containing a listing and short description of every file produced by recon-all (and -qcache), based on an 'ls' of an existing run.  this file can then be included in the subject dir of a subject (ie, copied there by recon-all).
 *describe stats and surf dir outputs
 *describe info in aseg.stats and aparc.stats files especially what is in the header (this info can be found in course powerpoints)
 *how to extract a label from aseg and aparc; difference between mri_extract_label, mri_binarize, and mri_vol2label 
 *-edit-aseg-with-surfs (test extensively first)
 *video on how to edit recon; instructions on how edit; what commands to run on one page
 *Document mris_left_right_register (added by maritza)
 *add mris_calc to the wiki 
 
== Fixing current documentation ==
 *update the rest of the tkmedit and tksurfer wiki pages
 *update ReconAllDevTable
 *create Recon Tables for other fs versions and get into routine of saving "stable branch" from ReconAllDevTable
 *MorphometryStats
 *update RecommendedReconstruction
 *get rid of or grab info from FsTutorial/MorphAndRecon for other pages?

== How to use FreeSurfer documentation ==
 *description on how to QA recon
 *description on how to work with various input files

== Testing ==
 *memprage -dura flag
 * -fix_mtl when running mris_make_surfaces to see surfaces frozen at MTL
