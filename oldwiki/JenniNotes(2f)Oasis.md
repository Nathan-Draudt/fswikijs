#acl LcnGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup.''
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/OASIS.aspx
----
<<BR>>
<<BR>>

= OASIS =
<<TableOfContents>>

== Summary ==

The OASIS (Open Access Series of Imaging Studies) Data is a project aimed at making MRI data sets of the brain freely available to the scientific community. By compiling and freely distributing MRI data sets, we hope to facilitate future discoveries in basic and clinical neuroscience. OASIS is made available by Dr. Randy Buckner at the Howard Hughes Medical Institute (HHMI) at Harvard University, the Neuroinformatics Research Group (NRG) at Washington University School of Medicine, and the Biomedical Informatics Research Network (BIRN). See http://www.oasis-brains.org/ for more information about the data set.

Surface reconstructions, subcortical segmentations, white matter parcellations, and surface parcellations of the OASIS MRI data was processed (beginning in October 2006) at MGH.

== People ==

Randy Buckner - rbuckner '''at''' wjh.harvard.edu (MGH, Harvard)
Dan Marcus - dmarcus '''at''' npg.wustl.edu (WashU)
Karl Helmer - helmer '''at''' nmr.mgh.harvard.edu (MGH)

== FreeSurfer Versions ==

'''!FreeSurfer version'''<<BR>>
Frozen on 10/05/2006:
{{{
/autofs/space/sake_019/users/freesurfer_oasis_100506
}}}

* In Dec 2006 a new version of mri_register was copied in to the frozen version, to fix a bug that was present.  In conjunction with this, the recon-all in that directory was updated.

* In June 2007 a new version of recon-all was written, recon-all-long.  This was never used on this set of Oasis data, but a copy of a few subject to use the longitudinal tools.

== Data Locations ==

'''UPDATE: the original drives sake 19 and 20 are no longer active.  a copy of the data was moved here prior to sake going offline:'''
{{{
/autofs/cluster/con_003/users/mert/OASIS/
}}} 

'''The FS-5.1 folder contains freesurfer recon of the data using FreeSurfer 5.1, conducted by Tian Ge and Mert Sabuncu.'''

== Special Issues ==

The normal recon process was performed on all subjects.  There are some test-retest subjects, but in these directories they were processed exactly the same way - not using any longitudinal analysis.

In addition to the normal stream (at the time) mri_cc was run on each subject, to generate aseg_with_cc.mgz.  mri_segstats was run on this to generate a stats file that contains stats on the corpus callosum (and other structures), stats/aseg_with_cc.stats

Lastly, the WM parcellation was run on all subjects, generating wmparc.mgz and stats/wmparc.stats

Some errors were found in the wmparcs, that were not fixed before I left.  These additional files were all removed from the publicly available set, and should be fixed and re-run before they are used.
