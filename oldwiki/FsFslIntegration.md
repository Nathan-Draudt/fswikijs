#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/FSL-FreeSurfer-Intergration.aspx
----
<<BR>>
<<BR>>



= FreeSurfer - FSL Integration =

This page captures notes on a grant proposal for integration/interoperability with FSL, for submission in October 2008.

== Aim 1. ==
Design and implement an integrated development, download and installation procedure for FSL and FS.
 * Have FSL read FS surfaces and MGZ
 * Have FSL understand FS coordinates and registration matrices.
 * CVS
 * bug tracking
 * building each other's source
 * integrated (cross-referencing documentation)
 * integrated installation
 * testing
 * Documentation, Training, FSL-FS Course

== Aim 2. ==
 * Using FS anat results for FSL functional analysis.
  * Implement BBR to register func to freesurfer anat
  * Map FS brainmask into functional space (instead of using functional to create mask)
  * Intensity normalize based on intensity of white matter or CSF (instead of whole brain).
  * Smooth raw data along surface
  * Smooth ACF along surface
  * Compute spatial FWHM on surface
  * Correct for multiple comparisons on surface or within a label
 * Using FS segmentations to initialize FIRST for accurate boundary placement?
 * Put FSL Mixed effects group analysis on QDEC backend.
 * ICA on surface (func and thickness studies).

== Aim 3. ==
Automated thalamic parcellation using DTI.
 * Rationalize coordinate systems
 * Automatic lobar labeling in FS.
 * Automatic propagation of these labels into FS-labeled thalamus using FSL tractography.
