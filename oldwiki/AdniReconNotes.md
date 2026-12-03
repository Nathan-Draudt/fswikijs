#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/ADNI.aspx
----
<<BR>>
<<BR>>

= Recon-all notes for ADNI subjects =
''see also: Buckner40Notes and BugsInProgress and QuickQaQdec''

'''Index''' <<TableOfContents>>

== FSv6.0 ==
Data processing notes for the most recent download of the ADNI data. These are the processing steps and the quality checking methods used to update our ADNI database. 
=== Cross-sectional Processing ===

Data location: /autofs/space/mreuter/ADNI/ADNI_v6.0

The directory is divided into the raw and processed directories for the 1.5T, 3T, and recently downloaded data. The processed directory is first divided between the cross-sectional and longitudinal data. All processing scripts can be found in the scripts directory. As of June 2019, the recently downloaded data (2018_download) has been processed cross-sectionally. 

=== Longitudinal Processing ===
As of June 2019, none of the longitudinal processing has been completed for the conversion from v5.3 to v6.0

== FSv6.0 testing ==
Winter/Spring '14-'15
Allison Moreau is working on testing the ADNI60 data for the v6.0 release. See the rough notes here: AdnidevtestV6 (to be summarized and added here when complete)

== FSv5.3.0 ==

=== 1.5T Images ===

Cross-sectional recons that passed QC (4,801 images) can be found here:

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/ADNI-1.5T-FS-5.3-Good
}}}
Folder names are Image IDs.

Longitudinal recons (4,013 images from 836 subjects) can be found here:

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/ADNI-1.5T-FS-5.3-Long
}}}
When multiple scans for a subject were collected in a single visit, the one with the best quality was used for longitudinal processing.
If two scans had similar quality, the one with smaller image ID was selected for longitudinal processing.

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/Tables/ADNI_1.5T.txt
}}}
contains information (Subjects ID, Roster ID, Image ID, Acquisition time, Age and Gender) for longitudinal images.

More complete information on the subjects (including age at each time point, demographic information, and 62 other columns) can be found here:
{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/ADNIMERGE2_1.5T.csv
}}}

Information on age, gender and fsid only can be found here:
{{{
/autofs/cluster/con_009/users/ADNI/tables/qdec.adni846.dat
}}}



=== 3T Images ===

Cross-sectional recons that passed QC (7,976 images) can be found here:

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/ADNI-3T-FS-5.3-Good
}}}
Folder names are Image IDs.

Longitudinal recons (4,283 images from 1,150 subjects) can be found here:

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/ADNI-3T-FS-5.3-Long
}}}
When multiple scans for a subject were collected in a single visit, the one with the best quality was used for longitudinal processing.
If two scans had similar quality, the one with smaller image ID was selected for longitudinal processing.

{{{
/autofs/cluster/con_003/users/mert/ADNI/download_june2014/Tables/ADNI_3T.txt
}}}
contains information (Subjects ID, Roster ID, Image ID, Acquisition time, Age and Gender) for longitudinal images.

=== Note that there is sample overlap between 1.5T and 3T data sets. ===
As noted on the ADNI website, the 3T MRI imaging protocol for ADNI GO is quite different from the 3T protocol used in ADNI1.
So maybe exclude subjects that have an RID<2000 when analyzing 3T images.



== FSv5.1.0 5/26/2011 ==
These subjects can be found here:

{{{
/autofs/cluster/con_002/users/ADNI
}}}
This set contains baseline/screening (aka month 0) and month 6, 12, 18, 24, 36 and 48 follow-up subjects, named by these scripts:

{{{
scripts/month0_subjs        (842 subjects)
scripts/month6_subjs        (741 subjects)
scripts/month12_subjs       (689 subjects)
scripts/month18_subjs       (295 subjects)
scripts/month24_subjs       (456 subjects)
scripts/month36_subjs       (261 subjects)
scripts/month48_subjs       (24 subjects)
}}}
All subjects contain a single mprage (subjid/mri/orig/001.mgz) taken from the [[https://ida.loni.ucla.edu/login.jsp|LONI website]] using the [[http://www.loni.ucla.edu/ADNI/Data/ADNI_Data.shtml|'best']] scan for that subject (as of Jan 2010, see [[http://adni.loni.ucla.edu/research/protocols/mri-protocols/#MRI_Quality_Control|definition of 'best scan']]), namely, the pre-processed file identifiable as the file with “N3” and ”Scaled” in the file name on the download page.

Subjects were processed with v5.1 freesurfer created 6 May 2011, found here in the ADNI dir:

{{{
freesurfer-5.1.0
}}}
Subjects failing the recon, prior to any manual intervention, include:
||'''subjid''' ||'''notes''' ||
||0618, 0618_m12, 0686, 0686_m6, 0973, 0973_m18, 1041, 0294_m18 ||need -cw256 due to FOV > 256 ||
||1224_m18, 1224_m24, 1218_m12 ||segfault during mris_fix_topology: wm.mgz has skull, ||
||0187_m18, 1120 ||Floating exception during mri_watershed ||
||1338, 0113_m6, 1215_m6 ||_!FindFacePath error during mris_fix_topology: wm.mgz has brainstem, wm.mgz has skull ||
||0258_m24 ||MRISalloc failure during mris_fix_topology: wm.mgz has skull ||
||1066_m24 ||no input files (no 001.mgz) ||
||1250_m24 ||Problem in COG calculation during mri_watershed ||




=== PD/T2 data ===
As of 30 Aug 2011, the following scripts define the available PD/T2 files, found in the subjects /mri/orig dir as PD.mgz and T2.mgz:

{{{
scripts/PD_T2_Month_0_subjs   (710 subjects)
scripts/PD_T2_Month_6_subjs   (614 subjects)
scripts/PD_T2_Month_12_subjs  (594 subjects)
scripts/PD_T2_Month_18_subjs  (257 subjects)
scripts/PD_T2_Month_24_subjs  (413 subjects)
scripts/PD_T2_Month_36_subjs  (255 subjects)
}}}
== FSv5.1.0 3/18/2011 ==
These subjects (the 'ADNI60') can be found here:

{{{
/autofs/cluster/freesurfer/test/adni60/release_tests/fs5.1_testing
}}}
=== Controls ===
||<tablewidth="200px"style="font-weight:bold; ;text-align:center">SubjID ||<style="font-weight:bold; ;text-align:center">Notes ||
||1288 || ||
||0934 || ||
||0886 || ||
||0545 || ||
||0813 || ||
||1301 || ||
||0123 || ||
||1251 || ||
||0369 || ||
||0403 || ||
||0031 || ||
||0657 || ||
||0257 || ||
||0866 || ||
||0538 || ||


=== MCI Stable ===
||<tablewidth="200px"style="font-weight:bold; ;text-align:center">SubjID ||<style="font-weight:bold; ;text-align:center">Notes ||
||0919 || ||
||0169 || ||
||0389 || ||
||0276 || ||
||0698 || ||
||0746 || ||
||0176 || ||
||0324 || ||
||0160 || ||
||0501 || ||
||1182 || ||
||0544 || ||
||1028 || ||
||1314 || ||
||0464 || ||


=== MCI Progressive ===
||<tablewidth="200px"style="font-weight:bold; ;text-align:center">SubjID ||<style="font-weight:bold; ;text-align:center">Notes ||
||0231 || ||
||0041 || ||
||0204 || ||
||0042 || ||
||0101 || ||
||0249 || ||
||1010 || ||
||0750 || ||
||0057 || ||
||0187 || ||
||0126 || ||
||1282 || ||
||0839 || ||
||0227 || ||
||0904 || ||


=== AD ===
||<tablewidth="200px"style="font-weight:bold; ;text-align:center">SubjID ||<style="font-weight:bold; ;text-align:center">Notes ||
||0029 || ||
||0606 || ||
||0543 || ||
||0083 || ||
||0341 || ||
||0889 || ||
||0786 || ||
||0010 || ||
||0328 || ||
||0535 || ||
||0093 || ||
||0474 || ||
||0891 || ||
||0129 || ||
||1205 || ||
