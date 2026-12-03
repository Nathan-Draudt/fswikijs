#acl WikiUserGroup:read,write,delete,revert All:
= Release Test Plan Sign-Off =
This page refers back to ReleaseTestPlan, which describes each test group which must be conducted prior to a release.  On this page, for each release, each test group is listed with info on who/what/where/when the test was conducted.

----
== Stable 6.0.0 ==
||'''Test Group''' ||'''Who''' ||'''Instructions''' ||'''Location''' ||'''Sign Off''' ||
||Buckner40 paired-analysis of versions ||Allison M. et al./Doug || Buckner40Adni60Testing || /space/freesurfer/subjects/test/buckner40/stable6 || (./) Doug||
||ADNI60 paired-analysis of versions ||Allison M. et al./Doug || Buckner40Adni60Testing || /space/freesurfer/subjects/test/adni60/stable6 || (./) Doug||
||3T and 7T hires stream ||Allison M./Bruce ||freesurfer-Linux-centos6_x86_64-stable-v6-beta-20151109 ||/space/freesurfer/subjects/test/hires/stable6 || (./) fischl ||
||Hippocampamal BrainstemSS || Eugenio ||  ||/space/freesurfer/subjects/test/hipposubfields/stable6 || (./) iglesias ||
||Aseg tests ||zkaufman ||  AsegTestNotes || /space/freesurfer/subjects/atlases/aseg_test/subject_data/test_date_20170119_022908 [[https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseNotes6.0?action=AttachFile&do=view&target=26.png|Plot]] || (./) zkaufman ||
||Longitudinal ||Lee/Martin || Longitudinalv6  ||/autofs/cluster/freesurfer/subjects/test/martin-testset/fs-stable-pub-v6.0.0-80ac5eb6 || (./) mreuter/ltirrell ||
||LME ||Lee/Martin || || (only parts used during longitudinal test above) || (./) mreuter ||
||Curvature atlas (.tif file)|| fischl/greve || || (?)h.folding.atlas.acfb40.noaparc.i12.2016-08-02.tif || (./) fischl/greve ||
||Cortical atlas (.gcs)|| fischl/greve || || (?)h.CDaparc.atlas.acfb40.noaparc.i12.2016-08-02.gcs (?)h.DKaparc.atlas.acfb40.noaparc.i12.2016-08-02.gcs (?)h.DKTaparc.atlas.acfb40.noaparc.i12.2016-08-02.gcs || (./) fischl / greve ||
||Aseg atlas (.gca) || Doug ||  || RB_all_(withskull)_2016-05-10.vc700.gca  || (./) fischl/greve ||
||Tracula ||Anastasia || || || (./) ayendiki ||
||Test subject 'bert' ||zkaufman || freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c freesurfer-Darwin-OSX-stable-pub-v6.0.0-2beb96c || /space/freesurfer/subjects/test/bert.daily_tests || (./) zkaufman ||
||Platform tests (Ubuntu, OSX) ||zkaufman ||freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c freesurfer-Darwin-OSX-stable-pub-v6.0.0-2beb96c || Tested on various course laptops (Ubuntu16, various OSX'es) ||  (./) zkaufman ||
||Parallel (-openmp1 -openamp4 -parallel) ||zkaufman || freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c  || /space/freesurfer/test/stable6/Openmp_test/launchpad/bert* (14.2hrs, 11.3hrs, 9.3hrs) /space/freesurfer/test/stable6/Openmp_test/launchpad/lima* (14.5hrs, 11.5hrs, 9.4hrs)|| (./) zkaufman ||
||freesurfer update (fs_update) ||zkaufman ||freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c ||/cluster/pubftp/dist/freesurfer/patches || (./) zkaufman ||
||freesurfer tutorial data  || zkaufman ||freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c || /space/freesurfer/test/stable6/Tutorial_test || (./) zkaufman ||
||Update Release Notes||zkaufman || ||https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseNotes || (./) zkaufman ||
||-autoreconX functionality ||zkaufman || freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c || /space/freesurfer/test/stable6/autorecon_test|| (./) zkaufman ||
||!T1T2 test ||zkaufman || freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c || /space/freesurfer/test/stable6/T1T2_test|| (./) zkaufman ||
||Manifest and size check ||zkaufman || || /space/freesurfer/test/stable6/Manifest|| (./) zkaufman ||


----
== Stable 5.3.0 ==
||'''Test Group''' ||'''Who''' ||'''When''' ||'''What''' ||'''Where''' ||
||Buckner40 and ADNI60 recon-all run and inspect ||Sita ||2 May 2013 ||stable-v5.2.0-20130426 (an early 5.3-beta) ||/autofs/cluster/birn/LEGACY/45/users/BWH/buckner_data/group_study_fs5.3.0_unedited /autofs/cluster/freesurfer/test/adni60/fs-stable5-13-04-16-pialfix ||
||Qdec Buckner40 age-thickness analysis ||Nick ||15 May 2013 ||stable-v5.3.0 ||/local_mount/space/terrier/1/scratch/fsfsl_course/freesurfer/subjects/buckner_data/tutorial_subjs/group_analysis_tutorial ||
||Buckner40 and ADNI60 paired-analysis of versions ||Doug ||2 May 2013 ||stable-5.3.0-BETA ||/autofs/cluster/freesurfer/test/NOTES/v53-vs-51.ppt ||
||Aseg tests ||Nick ||4 May 2013 ||5.3-beta-4May ||/autofs/cluster/freesurfer/subjects/aseg_test/aseg_test_results ||
||Longitudinal ||Martin || || || ||
||Tracula || || || || ||
||CVS || || || || ||
||Example subject 'bert' ||Nick ||11 May 2013 ||stable-v5.3.0-BETA-20130509 ||/autofs/cluster/freesurfer/test/subjects/x86_64/bert ||
||Tutorial subject 'good_output' || || || || ||
