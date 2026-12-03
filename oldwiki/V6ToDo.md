#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Version-6.aspx#fs-version-6-todos-before-release
----
<<BR>>
<<BR>>
<<BR>>

= FS Version 6 TODOs before release =
See also: ReleaseTestPlan

== code ==
||'''thing''' ||'''who''' ||'''TODO''' ||'''status''' ||
||openmp difference ||nicks ||running at least 10 instances of mri_em_reg reveals differences. track down in code || ||
||fix superclean, and itk threads ||nicks || || ||
||hires input ||nicks,natalia,doug, almoreau ||make sure v6 works with hires input, per natalia zaretskaya ||problem identified 11may by natalia. Allison M. checking hires recons from Jon P.'s (/Natalia) data set. ||
||hippocampal subfields ||iglesias, zkaufman,nicks ||test and document ||in progress ||
||Gifti bug ||nicks ||tim coulsans bugs || ||
||Cifti ||nicks ||build the cifti lib, talk to ruopeng about visualizing ||tim c. has non-Qt code ||
||freeview ||astevens ||does it have everything we need? any bugs?  those intensity thingys do-hickeys, ctrl-left click; save point goto point, see FreeviewDevelopment ||? ||
||mni/perl failure ||zkaufman,nick ||poorly aligned data will fail with new versions of perl. mritotal:460 (on mac and centos7), use 'hc' subject to replicate; perl version check in recon-all ||needs fixing ||
||mni header eliminate ||zkaufman,nicks ||eliminate build dependency on mni 'toolset' ||next release ||
||mritotal replaced by mri_robust_register ||nicks,mreuter ||711atlas ||next release ||
||scanner coordinate thing ||greve,reuter ||something todo with autoalign coords ||next release ||
||gca longitudinal intensity subject differences ||fischl || ||next release ||
||fsaverage data ||zeke, nicks ||split-out fsaverage data so that updates are tracked ||next release ||
||control points problem ||amoreau, astevens ||replicate and fix, send example to bruce ||postponed until problem identified ||
||gradient directions ||greve || ||DONE ||
||-hires flag ||nicks ||changes to recon-all -hires flag (no longer skips aseg) ||DONE ||
||exvivo label naming ||nicks, ani ||add _exvivo to perirhinal (and BA???) label names in fsaverage ||DONE ||
||peri-entorhinal labels ||jean, ani ||fix whatever is wrong with them ||DONE ||
||compressed DICOM ||greve ||mri_convert calls dcmrle/jpeg ||DONE ||
||recon-all tal issue ||nicks ||compare dev to stable recon-all and update dev with stable changes ||DONE ||
||schwartz target fallback for tal ||nicks ||if tal fails try with alternate atlas b4 trying mritotal ||DONE ||
||cortical white matter ||nicks, jean ||remove 'cortical' from the term cortical white matter and change to 'cerebral' ||DONE ||
||megha data ||nicks ||mert tian data in distribution ||DONE (not going to distribute in release) ||
||.thresh ||ani, ayendiki, nicks ||generate .thresh files for exvivo labels ||DONE ||
||BA labels ||ayendiki,fischl ||fix whatever is wrong with them ||DONE ||
||wmsa outside pial surface ||nicks ||ask if this should happen (nicks subject and also hipposf test subj) FIXED by bruce ||DONE ||
||.xdebug droppings ||nicks ||get rid of mris_calc and mris_curvature_stats .xdebug file creation junk ||DONE ||


== build ==
||'''thing''' ||'''who''' ||'''TODO''' ||'''status''' ||
||git ||zkaufman ||switch from cvs to git ||After v6.0 code freeze ||
||Mac openMP ||zkaufman ||get openMP functionality in build ||Done ||
||Mac==Linux results ||zkaufman ||get platform results to equal each other ||? ||
||tixblt ||zkaufman ||remove this lib dependency by #ifdef'ing calls ||? ||
||Mac tktools (1) ||zkaufman ||stop tktools build and distribute binaries only ||Done ||
||Mac tktools (2) ||zkaufman ||stop tktools build and distribute binaries only ||To be completed right before release. ||
||cento7 build ||zkaufman || ||Done (nike) ||
||patch support ||greve,zkaufman ||better support for updates/patches ||Done (via fs_update binary) Need to make a wiki page describing ||
||cuda ||zkaufman ||change /usr/pubsw/packages/CUDA/current to latest cuda and build against it || ||
||freesurfer-lite ||zkaufman, nicks ||script which copies bare-minimum freesurfer to run recon-all || ||
||libnetcdf ||zkaufman, nicks ||Figure out how to force build to use /usr/pubsw/packages/mni instead of /usr/lib64 ||ToDo ||


== test ==
||'''thing''' ||'''who''' ||'''TODO''' ||'''status''' ||
||ReleasePlan wiki page ||nicks,zkaufman ||update this, and create a Checklist page (including GUI testing) ||? ||
||first-pass dev testing:<<BR>> - recon-all on buckner and adni60<<BR>> - T2<<BR>> - longitudinal<<BR>> - tracula<<BR>> - CVS<<BR>> - hippo subfields<<BR>> - WMSA<<BR>> - other flags<<BR>> ||greve,<<BR>> nicks,<<BR>> zkaufman,<<BR>> mreuter,<<BR>> ayendiki,<<BR>> lzollei ||run tests using 'dev', inspect, group comparison to v5.3 ||? ||
||SPGR tests ||lee,nicks ||make sure SPGR (GE) subjects recon properly; get two subjects from D.Salat || ||
||aseg test ||nicks ||AsegTestNotes || ||
||hypo testing ||lindemer, nicks ||inspect hypo labeling on 'nicks' data and create nightly test ||? ||
||test subjects on Mac ||zkaufman ||Run a subset of the buckner and adni subjects for comparing Mac v Linux ||In progress ||
||test subjects on Centos 7 (nike) ||zkaufman ||Run a few subjects to ensure platform compatibility (no perl or glib problems) ||In progress ||
||openmp (-parallel) vs. single thread testing on mac and linux ||nicks,zkaufman ||is there a significant difference in results? yes.  need to run at least 10 separate instances of mri_em_reg to reveal the difference ||In progress ||
||other platform tests (Ubuntu, Debian) ||zkaufman ||run recon-all and guis using centos build on these other platforms ||in progress ||


== documentation ==
||'''thing''' ||'''who''' ||'''TODO''' ||'''status''' ||
||recon-all update ||nicks ||update help text within recon-all script ||? ||
||ReleaseNotes ||nicks ||update with all the newest features and bug fixes, add pictures identifying areas of change from v5.3 ||? ||
||ProjectHelp ||nicks ||implement incentive program to improve documentation ||? ||
||wiki help ||zkaufman,nicks ||finish the bit of scripting to get the .help.xml files into a wiki page || ||
||v?.? recon-all table||?||create new wiki with updated recon-all table for final new stable version released|| ||


== timeline ==
