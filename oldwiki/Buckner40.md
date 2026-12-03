#acl WikiUserGroup:read,write,delete,revert All:


= Buckner40 =

== Looking for demographics/subject information? ==
If you work or collaborate with the Lab for Computational Neuroimaging and/or Randy Buckner, you may be granted access to view the identifiable data. Information about the identifiable data used to build the atlases can be found on the AtlasSubjects wiki. If you do not have access to that wiki or the data presented on there & think you should, please contact Allison Stevens (astevens AT martinos dot org). 


== About the Buckner40 ==
The 'Buckner40' is a moniker given to a set of subjects originating from a [[ftp://surfer.nmr.mgh.harvard.edu/pub/data/buckner_public_distribution.README.txt|Washington University AD study by R. Buckner et al.]].  The subjects are used in freesurfer for the following:

 * creation of the cortical atlas
 * creation of the subcortical atlas
 * creation of the 'fsaverage' subject
 * tutorial subjects used for the freesurfer course


In practice, the 'Buckner40' is not a unified set of subjects used for all these purposes.  Some notes on this:

 * cortical atlas
  * used to create {{{?h.curvature.buckner40.filled.desikan_killiany.2009-03-04.gcs}}}
  * 40 subjects
  * not publicly available because this set hasnt been de-identified
  * manual parcellation files prevent easy merging with the other sets
  * the manual segmentation labeling protocol for cortical parcellation was defined by the Center for Morphometric Analysis ([[CMA]]), and [[attachment:CMA_parcellation_may_2004.pdf|documented here]]
 * subcortical atlas
  * used to create {{{RB_all_2008-03-26.gca}}} and {{{RB_all_withskull_2008-03-26.gca}}}
  * 39 subjects
  * a few of these are not found in the 40 used in the cortical atlas
  * not publicly available because this set hasnt been de-identified
  * manual segmentation files prevent easy merging with the other sets
  * the manual segmentation labeling protocol was performed by the Center for Morphometric Analysis ([[CMA]]), and [[attachment:CMA_segmentation_may_2004.pdf|documented here]]
 * 'fsaverage' subjects
  * used to create {{{fsaverage}}} as distributed in FREESURFER_HOME/subjects (and dev/distribution/average/fsaverage.tar.gz)
  * 40 subjects
  * renamed and de-identified set extracted from the cortical atlas set
 * tutorial subjects
  * 40 subjects
  * renamed and de-identified set extracted from the cortical atlas set
  * used in the tutorial and [[ftp://surfer.nmr.mgh.harvard.edu/pub/data|distributed on the web]]
  * periodically reprocessed by recon-all and checked, see Buckner40Notes
  * used for testing, see Buckner40Adni60Testing

<<BR>>
== FOR INTERNAL LCN FACULTY, THIS PAGE ALSO EXISTS ON SHAREPOINT ==
https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Buckner-40.aspx
----
<<BR>>
<<BR>>
