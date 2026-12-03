= OASIS =
[[TableOfContents]]

== Summary ==

The OASIS (Open Access Series of Imaging Studies) Data is a project aimed at making MRI data sets of the brain freely available to the scientific community. By compiling and freely distributing MRI data sets, we hope to facilitate future discoveries in basic and clinical neuroscience. OASIS is made available by Dr. Randy Buckner at the Howard Hughes Medical Institute (HHMI) at Harvard University, the Neuroinformatics Research Group (NRG) at Washington University School of Medicine, and the Biomedical Informatics Research Network (BIRN). (http://www.oasis-brains.org/)

Surface reconstructions, subcortical segmentations, white matter parcellations, and surface parcellations of the OASIS MRI data was processed (beginning in October 2006) at MGH.

== People ==

Randy Buckner - rbuckner '''at''' wjh.harvard.edu (MGH, Harvard)
Dan Marcus - dmarcus '''at''' npg.wustl.edu (WashU)
Karl Helmer - helmer '''at''' nmr.mgh.harvard.edu (MGH)

== FreeSurfer Versions ==

'''!FreeSurfer version'''[[BR]]
Frozen on 10/05/2006:
{{{
/autofs/space/sake_019/users/freesurfer_oasis_100506
}}}

* In Dec 2006 a new version of mri_register was copied in to the frozen version, to fix a bug that was present.  In conjunction with this, the recon-all in that directory was updated.

* In June 2007 a new version of recon-all was written, recon-all-long.  This was never used on this set of Oasis data, but a copy of a few subject to use the longitudinal tools.

== Data Locations ==

There are currently 2 partitions with OASIS recons on them:
{{{
/space/sake/19/users/oasis
/space/sake/20/users/oasis
}}}

All of the subjects are linked into one directory, and this should be used as the SUBJECTS_DIR
{{{
/space/sake/19/users/oasis
}}}

=== Special Issues ===

The normal recon process was 
