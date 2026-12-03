#acl LcnGroup:admin,read,write,delete,revert All:
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Bammer120.aspx
----
<<BR>>
<<BR>>

= Bammer120 =

The 'Bammer120' dataset is the data used in the paper [[http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4411010/|Reliability of brain volume measurements: A test-retest dataset]].  This data can be download from their [[https://figshare.com/collections/Test_Retest_Reliability_of_Brain_Volume_Measurements/929651|FigShare site]].  From that site, a description of the data:

Evaluation of neurodegenerative disease progression may be assisted by quantification of the volume of structures in the human brain using magnetic resonance imaging (MRI). Automated segmentation software has improved the feasibility of this approach, but often the reliability of measurements is uncertain. We have established a unique dataset to assess the repeatability of brain segmentation and analysis methods. We acquired 120 T1-weighted volumes from 3 subjects (40 volumes/subject) in 20 sessions spanning 31 days, using the protocol recommended by the Alzheimer's Disease Neuroimaging Initiative (ADNI). Each subject was scanned twice within each session, with repositioning between the two scans, allowing determination of test-retest reliability both within a single session (intra-session) and from day to day (inter-session). To demonstrate the application of the dataset, all 3D volumes were processed using FreeSurfer v5.1. The coefficient of variation of volumetric measurements was between 1.6% (caudate) and 6.1% (thalamus). Inter-session variability exceeded intra-session variability for lateral ventricle volume (P<0.0001), indicating that ventricle volume in the subjects varied between days.

The data was downloaded and stored here at the Martinos Center:
{{{
cd /space/freesurfer/subjects/test/bammer120/download/929651.zip
}}}

and extracted to here:

{{{
cd /space/freesurfer/subjects/test/bammer120/test-retest_data
}}}
