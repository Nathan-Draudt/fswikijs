#acl WikiUserGroup:read,write,delete,revert All:
= Release Test Plan =
Prior to the release of a new version, the following tests must be conducted.  The TestPlan page is an overview of testing in general.  In contrast, this ReleaseTestPlan page is intended as a formal listing of specific tests which are quite time-intensive, but which we hope encompass test coverage of enough system functionality to be as confident of the quality of a release as we can afford to be.  The wiki page ReleaseTestPlanSignOff has a section for each release which lists each test group along with: who conducted the test, when, and where the test results reside.

Because freesurfer is inherently difficult to test (there is no 'gold standard' by which we define whether it produces 'correct' results or not), we must rely on a mixture of qualitative analysis, and quantitative comparisons.  Here is a summary of each test group which must be conducted, followed below by descriptions:

 * Buckner40 and ADNI60 recon-all run and inspect
 * Qdec Buckner40 age-thickness analysis
 * Buckner40 and ADNI60 paired-analysis of versions
 * Aseg tests
 * Longitudinal
 * Tracula
 * CVS
 * Make Average Subject
 * Example subject 'bert'
 * Tutorial subject 'good_output'

== Qualitative Testing ==
=== Buckner40 and ADNI60 recon-all run and inspect ===
Before every release of FreeSurfer versions, Buckner 40 and ADNI 60 datasets should be run and the results should be visually inspected. This constitutes the first step of testing the results. Visual inspection includes checking the surfaces, volumes, segmentation and also comparing them against the older versions to check whether the newer version made the results better or worse. When comparing the older and newer versions, it's probably a better idea to compare the unedited datasets in both versions.

For more info on the Buckner40, refer to the following wikis.

 * https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Adni60Testing
 * https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Notes

For more info on the ADNI data, refer to the following wiki.

 * https://surfer.nmr.mgh.harvard.edu/fswiki/AdniReconNotes

=== Qdec Buckner40 age-thickness analysis ===
Before running the analysis, -qcache should be run on the datasets after the edits are done (if applicable).   Do this on a Centos6_x86_64 and a Mac Lion platform.

== Quantitative Testing ==
=== Buckner40 and ADNI60 paired-analysis of versions ===
Refer to these wikis for more details on paired analysis and GLM.

 * https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/GroupAnalysis
 * https://surfer.nmr.mgh.harvard.edu/fswiki/PairedAnalysis

The paired analysis that's done on the datasets for testing purposes is slightly different from what is mentioned in the paired analysis wiki, because the data is in different directories. The idea is to compare the thickness results between the older version and the newer version.

First, create an fsgd file. Here's an example of the fsgd file that needs to be created for this analysis.

{{{
/autofs/cluster/freesurfer/subjects/test/adni60/stable6/group.fsgd
}}}
Run the following commands for summary analysis of the two versions.

{{{
cd /path/to/the/old/version/data/
groupstats --o groupstats --fsgd group.fsgd --fwhm 0 --fwhm 10
}}}
{{{
cd /path/to/the/new/version/data/
groupstats --o groupstats --fsgd group.fsgd --fwhm 0 --fwhm 10
}}}
When you run groupstats, you have to specify a list of subjects OR and FSGD file (from which it gets the subject list). The FSGD file offers a few more advantages (eg, it will compute age maps if your FSGD has age, or AD-vs-Healthy if it has that in it). The FSGD file is not applicable if we do not have demographics to test.

Run the following commands for paired analysis between the two versions.

{{{
cd /path/to/parent/dir/ (* the directory above the old and new version directories, ie. the parent directory of these subdirs)
groupstatsdiff --g1 old_version/groupstats --g2 new_version/groupstats --o new_version/groupstatsdiff_<oldversion>_to_<newversion>
}}}
The output of groupstatsdiff includes maps of different global measures (cortical thickness, surface area, or volume) and stats on ROIS. For the maps, we primarily look at the cortical thickness map to see if the average cortical thickness across subjects is different between the version being test and the previous version.

To view these maps (for both lh and rh), you would use the following commands:

{{{
tksurfer fsaverage lh inflated -aparc -ov groupstatsdiff/maps/glm.diff.thickness.lh.sm10/osgm/sig.mgh -t groupstatsdiff/maps/diff.thickness.lh.sm10.mgh
}}}
{{{
tksurfer fsaverage rh inflated -aparc -ov groupstatsdiff/maps/glm.diff.thickness.rh.sm10/osgm/sig.mgh -t groupstatsdiff/maps/diff.thickness.rh.sm10.mgh
}}}
For any of the other maps, simply switch out the path to the other map of interest.

Areas of the brain that have a significantly different average thickness should be checked for outliers. To do so, click on the areas of largest different and look at the time course plot to see if any time points are very different. The units of the y-axis is mm, so outliers under 1 aren't really a problem.

Outlier subjects should be checked in Freeview. To figure out which subject is an outlier, you can use MATLAB and load in a table file that lists the subjects in the order they were given to groupstats. For example:

{{{
>> cd groupstatsdiff/rois
>> [aseglh subjname roiname] = fast_ldtable('diff.aseg.lh.volume.dat');
>> k = strmatch('Left-Putamen',roiname);
>> plot(aseglh(:,k))
>> plot(aseglh(:,k),'+-')
>> subjname(<# from time course>,:)
ans = <subjid>
}}}
Doug has a script that loads two different version results for the same subject in the same subject window- it's called fvcompare. This is distributed in FreeSurfer and can be used to compare the old vs. new results for outlier subjects.

If the subjects from the 2 groups/versions are in different SUBJECTS_DIRs, then run something like

{{{
fvcompare --s1 subject1 --sd1 DEV_SUBJECTS_DIR --s2 subject2 --sd2 STD_SUBJECTS_DIR --n1 dev --n2 stable
}}}
If the subjects have the same name but in different SUBJECTS_DIR, then

{{{
fvcompare --s  subject --sd1 SUBJECTS_DIR1 --sd2 SUBJECTS_DIR2
}}}
Lee also made a script that calculates a significance map of percent differences between two groups/versions for each measure. It is found here:

{{{
/autofs/space/vermis_001/users/ltirrell/make-pctdiff_sig.csh
}}}
Usage: source freesurfer, then run /autofs/space/vermis_001/users/ltirrell/make-pctdiff_sig.csh /path/to/groupstatsdiff/output

This will produce one pctdiff*_sig.mgh file per measure.

This can be viewed in freeview using a command like this, where you can switch between different overlays to compare them:

{{{
tksurferfv fsaverage rh inflated -aparc \
-ov <diffdir>/maps/glm.diff.thickness.rh.sm10/osgm/sig.mgh \
-ov <diffdir>/maps/pctdiff.thickness.rh.sm10_avg.mgh \
-ov <diffdir>/maps/glm.diff.thickness.rh.sm10/osgm/pctdiff.thickness.rh.sm10_sig.mgh \
-t <diffdir>/maps/pctdiff.thickness.rh.sm10.mgh
}}}
To check the differences in aseg results between two versions, Lee created a script (sort_data.csh) that sorts the roi results of groupstatsdiff, so the structures that changed the most are at the top of the list, as well as forms significant clusters from the maps.

Copy this file to the groupstatsdiff output dir, and run source ./sort_data.csh

There are two output files-

sorted_sig_rois: Results from the ROI analyses, concatenated into one file,  with the regions sorted by their level of significance (> 2 or < -2 are significant)

cluster_summaries: All the significant clusters from the maps created by groupstatsdiff

These are easier to look at than opening up all the individual text files in the various glm* directories output by groupstatsdiff.

To check rois that are significantly different (from sorted_sig_rois) for outliers, open matlab and run something like:

{{{
>> cd /path/to/data/groupstatsdiff/rois
>> [aseglh subjname roiname] = fast_ldtable('diff.aseg.lh.volume.dat');
>> k = strmatch('Left-Putamen',roiname);
>> plot(aseglh(:,k))
>> plot(aseglh(:,k),'+-')
}}}
*Change to rh for the right hemisphere rois.

We have been documenting our results of discovered problems, overall differences, outliers, etc. in a spreadsheet- https://docs.google.com/spreadsheets/d/1hHTL5e0v2luJ9iuThsgwntsUlCWWQ4UXgxvAJKDPCT8/edit?usp=sharing

##{{{
##/autofs/space/birn_045/users/BWH/buckner_data/fsgd.paired.analysis
##cd /path/to/the/data/
##mris_preproc --target fsaverage --hemi lh --meas thickness --out lh.thickness.mgh --fsgd fsgdfile
##mri_surf2surf --s fsaverage --hemi lh --fwhm 5 --sval lh.thickness.mgh --tval lh.thickness.sm05.mgh
##}}}
##Repeat the above commands for the other version which is being compared to this. Then run
##{{{
##fscalc versionA.mgh sub versionB.mgh -o versionA-B.mgh
##mri_glmfit --surface fsaverage lh --y versionA-B.mgh --osgm --glmdir outputdirectory
##}}}
##To view the results,
##{{{
##tksurfer fsaverage lh inflated -annot aparc.annot -fthresh 2 -overlay outputdirectory/osgm/sig.mgh
##}}}
=== Aseg tests ===
Please refer to this wiki for more info on running the aseg tests.

 * https://surfer.nmr.mgh.harvard.edu/fswiki/AsegTestNotes

=== Longitudinal ===
Following are the steps to run ADNI longitudinal datasets for testing purposes.

{{{
cd /autofs/cluster/freesurfer/test/adni60/scripts

./create_origs.sh table-m0-m12-m24.qdec.txt ../origs ../<dirname-cross>
}}}
The above script will create {{{dirname-cross}}} and the subject dir file structure, where the {{{orig/001.mgz}}} are linked to save space. Martin recommends using the convention <dirname-cross> as e.g. {{{fs5.2-cross}}} or {{{fs-stable5-13-05-01-cross}}} so naming convention should be {{{fs-<version>-<date>-cross}}} or {{{fs<version>-cross}}}, if it is one of the fixed and released versions. He also recommends to keep the cross runs separate from the longitudinals, which is why cross should be in the filename.

After running the above scripts, run the following scripts on launchpad.

{{{
cd /autofs/cluster/freesurfer/test/adni60/scripts

source <the right fs version!>

long_submit_jobs --qdec table-m0-m12-m24.qdec.txt --cdir ../<dirname-cross> \
--cross --bdir ../<dirname-long> --base --long \
--pause 10 --queue max100 --max 300

--pause controls the pause between submissions (should be at least 10 sec)
--queue can select the queue on launchpad
--max can be passed separately so the script waits after submitting (here) 300 jobs in order not to overflow the queue. Also helpful if you use a different queue and want to limit the jobs yourself.
}}}
This script needs to be kept running (keep shell open). It can be restarted, but only if no jobs are still queued on the cluster! Otherwise it may submit jobs twice. The script will

 1. submit the cross sectionals in {{{<dirname-cross>}}}
 1. once the {{{norm.mgz}}} is there for all time points, it will submit the bases and ouput them into the <{{{dirname-long>}}}, it should be something like {{{fs-stable5-13-05-01-long}}} (replacing 'cross' with 'long' in {{{<dirname-cross>}}})
 1. once all cross and bases are done, it will start the longitudinal runs

Once this is complete, a paired analysis can be performed both on the cross and the long directories on all subjects all time points.

=== Tracula ===
Run the test_tracula script on both a linux and mac.  This script runs the trac-all commands in the tutorial and compares the results to known-good versions of output data (volumes and text files).  Also, the Tracula tutorial should be followed on this data to make sure the pictures on the wiki match that produced by the test_tracula script.

=== CVS ===
something similar to test_tracula...

=== Make Average Subject ===
Run make_average_subject using two subjects to make sure it completes.

== One-off Testing ==
=== Example subject 'bert' ===
A recon-all run of 'bert' is run every other night on tensor as part of regular testing of stable.  It should be inspected and a copy of it copied to /space/freesurfer/subjects/bert, as that becomes the copy that is included in the distribution.

=== Tutorial subject 'good_output' ===
