#acl WikiUserGroup:read,write,delete,revert All:
= Aseg Atlas Testing =
----
'''These notes supplement the AsegOptimization notes created by Xiao Han.'''

'''See also AtlasSubjects for notes on how to build the aseg atlas.'''
----
<<TableOfContents>>
== Setup ==

The aseg tests should be run on machine launchpad. 
{{{
$> ssh launchpad
}}}

All previously run test subjects used for the aseg tests are located here:
{{{
$> cd /space/freesurfer/subjects/atlases/aseg_test/subject_data
}}}

If you're testing a new atlas (RunMode 1 and RunMode 2 below), then copy the new atlas to the scripts directory and change the symbolic link file named ATLAS to point to it, for example:

{{{
$> cp /space/freesurfer/centos6_x86_64/dev/average/RB_all_2014-08-21.gca /space/freesurfer/subjects/atlases/aseg_test/scripts/
$> cd /space/freesurfer/subjects/atlases/aseg_test/scripts/
$> rm ATLAS
$> ln -s RB_all_2014-08-21.gca ATLAS
}}}
'''''Note:''''' If you are testing the stable build, replace the dev path above with the path to the stable version.

== Step 1: Using the run_aseg_tests.csh script ==

Once you have created the ATLAS symlink, you can run the {{{run_aseg_test.csh}}} script. The script runs in 3 different modes which are described in more detail below. Regardless of the mode you run it in, it will generate an aseg for the 26 GE and Siemens subjects specified at the top of the script. 

During atlas creation, a nu.mgz has to be created. When the atlas is applied to a new data set (like these aseg test subjects), it takes a nu.mgz as input. It is important to make sure that the nu.mgz of the aseg test subjects was created in the same way as the nu.mgz was created during atlas construction. So, you must run the aseg test subjects with the same version of freesurfer as what was used to create the atlas you are going to test with.  You can look at the script for more details about each step. Run the script as follows:

{{{
$> cd /space/freesurfer/subjects/atlases/aseg_test/scripts
$> ./run_aseg_tests.csh
Press 1 then return, if you want to run the binaries only method.
Press 2 then return, if you want to run the gca-apply method.
Press 3 then return, if you want to run the full recon-all pipeline.
}}}

A brief description of the different !RunModes is provided below:

=== RunMode 1 (specific binaries) ===
!RunMode 1 (this is the method typically used by Bruce) allows the user to set specific binaries to create the aseg. This method requires you to put the binaries you want to use for the test in {{{/space/freesurfer/subjects/test/aseg_test/scripts/bin}}}. In that directory, there is a script to copy the six essential binaries:

{{{
$> cd /space/freesurfer/subjects/test/aseg_test/scripts/bin
$> ./cp_bins /space/freesurfer/centos6_x86_64/dev/bin
}}}

where {{{/space/freesurfer/centos6_x86_64/dev/bin}}} is replaced with where ever you built your binaries to use for this test. Additionally, since !RunMode 1 only runs specific binaries, a directory must already exist which contains the recon-ed subjects. The script will look in the {{{aseg_tests/subjects_data}}} directory and ask you which directory the new binaries and atlas should be run against. In the following example we choose the last set of test data:

{{{
RunMode 1 and 2 require a pre-existing set of recons.
Please choose a test run from the following set.

  gca_08_15_2006/
  gca_08_16_2006/
  gca_08_23_2006/
  test_date_20070809/
  test_date_20080328/
  test_date_20110326/
  test_date_20130121/
  test_date_20130504/
  test_date_20160517_171515/
  test_date_20160520_173611/
  test_date_20160607_132423/
  test_date_20160629_123919/

test_date_20160629_123919 
}}}

Finally, the script will prompt the user for {{{FREESURFER_HOME}}}. This is so it can compute the overlap between the aseg and the manual labels. Usually the user will just want to enter {{{/usr/local/freesurfer/dev}}}:

{{{
Lastly, please enter path to FREESURFER_HOME, then press return.
/usr/local/freesurfer/dev
}}}

=== RunMode 2 (gca-apply method) ===

!RunMode 2 (this is the method typically used by Doug) and !RunMode 1 are very similar, except !RunMode 2 uses the gca-apply binary to create the aseg instead of using the binaries in the {{{bin}}} directory as in !RunMode 1 . Like !RunMode 1, !RunMode 2 must run against already recon-ed subjects. The script will look in the {{{aseg_tests/subjects_data}}} directory and ask you which directory the {{{gca-apply}}} and atlas should be run against:

{{{
RunMode 1 and 2 require a pre-existing set of recons.
Please choose a test run from the following set.

  gca_08_15_2006/
  gca_08_16_2006/
  gca_08_23_2006/
  test_date_20070809/
  test_date_20080328/
  test_date_20110326/
  test_date_20130121/
  test_date_20130504/
  test_date_20160517_171515/
  test_date_20160520_173611/
  test_date_20160607_132423/
  test_date_20160629_123919/

test_date_20160629_123919 
}}}

Finally, the script will prompt the user for {{{FREESURFER_HOME}}}. This is so it can compute the overlap between the aseg and the manual labels. Usually the user will just want to enter {{{/usr/local/freesurfer/dev}}}:

{{{
Lastly, please enter path to FREESURFER_HOME, then press return.
/usr/local/freesurfer/dev
}}}

=== RunMode 3 (full recon-all) ===
!RunMode 3 (this is the method typically used by Zeke) does not care about the ATLAS symlink created in the {{{scripts}}} directory. Instead it simply performs a full recon-all on the original subject data. It doesn't require pre-existing subject data, instead it will extract the original subjects to a new directory {{{aseg_test/subject_data/test_date_YYYYMMDD_HHMMSS}}}. The script will prompt the user for {{{FREESURFER_HOME}}} which it will use to recon the data. Typically the user will enter {{{/usr/local/freesurfer/dev}}}:

{{{
Lastly, please enter path to FREESURFER_HOME, then press return.
/usr/local/freesurfer/dev
}}}

== Step 2: Producing Aseg test result bar charts for matlab ==
Once all 26 jobs have completed, goto any machine and:

{{{
$> cd /space/freesurfer/subjects/atlases/aseg_test/aseg_test_results
$> ./tabular_results.csh
$> matlab
matlab>> show_results
}}}

The script [[attachment:tabular_results.csh]] takes the log files from the most recent and some prior test runs, as listed in the file 'test_run_ids', and creates Dice summary files for each test subject.  Then it displays some help info on scripts that can be run in matlab.

Next we open Matlab and run the script [[attachment:show_results.m]].  This produces slides showing the Dice coefficients for all 26 subjects (one graph for each subject) showing all previous plus the most current result (which is the far right bar in the bar chart).  View the file [[attachment:test_run_ids]] for info on the nature of each test run, so that a determination can be made as to whether results are better or worse.  The far left result (test run #1) should always be the results from the public distribution asegger.

You can also produce bar charts for individual structures with the [[attachment:show_label_all_subjects.m]] script.  show_label_all_subjects(17) produces Dice charts for each subject for the left (structure #17) hippocampus.

The show_label_all_subjects() script produce the TIFF files deposited in the directory {{{/space/freesurfer/subjects/atlases/aseg_test/aseg_test_results}}}.

There is also the script [[attachment:show_labels_one_subject.m]].
