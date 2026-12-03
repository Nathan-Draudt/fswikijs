#acl AdminGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/February-2006-FreeSurfer-Release.aspx
----
<<BR>>
<<BR>>

= February 2006 FreeSurfer Release =

== Countdown ==

Released March 6

== Goals ==

 * Post new 'stable' release, containing reliable auto-segmentation functionality, and bug fixes
 * Basic automated testing of nightly-build 'dev' code base
 * Updated documentation (wiki)

== Work Items ==
A. aseg (xiao)
  1. make aseg work for data originating from different pulse sequences or manufactuers than the training data used to build the atlas.  currently, the subcortical atlas is built from Siemens scans, and the aseg results will be quite poor if the input data is from a GE scanner.  we have sw that can improve this situation a lot, but it's not very stable, and this cross-sequence option will make the aseg on Siemens data worse.
  2. testing to optimize the default parameters for the subcortical segmentation.
  3. testing of a new subcortical atlas (asegs should be better than the current atlas).
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || done ||
  || 3 || 100% || done ||

B. recon-all improvements (doug)
  1. linear pipeline: in recon-all, re-naming of stuff so that files don't get overwritten later in the stream.
  2. test accuracy of aseg and aparc w/ mri_pretess.
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || done ||

C. miscellaneous (doug)
  1. total intercranial volume, using randy's method to align to talairach with skull.
  2. fixing tkmedit so that it implements -overlay-reg-identity properly.
  3. mri_surf2surf - mapping across hemispheres.
  4. mri_glmfit (new version of mris_glm) - mostly just need to document.
  5. mris_preproc - surface-based preprocessor script for mri_glmfit (does not exist but not hard).
  6. correction for multiple comparisons (mri_surfcluster).
  7. improve editing of wm with aseg
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || done ||
  || 3 || 100% || done ||
  || 4 || 100% || done ||
  || 5 || 100% || done ||
  || 6 || 100% || done ||
  || 7 || 100% || done ||

D. talairach failure detection, incorporated into recon-all (nick, laurence, doug)
  1. create Matlab-compiled binary and test in recon-all stream.
  2. code in C and test in recon-all stream.
  || Item # || % complete || Expected date of completion ||
  || 1 || 20% || postponed till after release ||
  || 2 || ? || ? ||

E. automated testing of nightly build (kevin, nick)
  1. basic tests of recon'd bert data
  2. tests of buckner 40+5
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || manual testing performed by Jenni, Ev and Naranjini ||

F. verifying talairach coordinates (see VerifyTalCoords), when tal xform is known good, of: (nick, david)
   1. individual surfaces and volumes
   2. average surfaces and volumes
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || done ||

G. fix manual labelling (ev) done.

H. documentation, see WikiUpdates (jenni, et al.) done.

I. average subject:
  1. average subject area calculation (doug)
  2. fix make_average_subject (doug)
  3. create new average subject to replace average7 (jenni?)
  4. multiple comparisons (doug)
  || Item # || % complete || Expected date of completion ||
  || 1 || 100% || done ||
  || 2 || 100% || done ||
  || 3 || 100% || done ||
  || 4 || 100% || done ||
