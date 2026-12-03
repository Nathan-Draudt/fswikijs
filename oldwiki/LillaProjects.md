#acl BabyBrainGroup:read,write,delete,revert All:
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Lilla-Zollei-Projects.aspx
----
<<BR>>
<<BR>>


== Projects ==

w/ Ellen Grant
 *CHD - congenital heart disease
 *Abbott

w/ Nadine and Ellen Grant
 *BabyBold
  
Other
 * [[OntogenyProject]] (name changed from "SIDSProject")

Unfunded work
 * Pedistroke
 * Bangladesh (w/ Nadine)

== Grant Information ==

|| Grant Title || Co-PI/Collaborator || Number ||
|| Development of cortical surface based tools for healthy control infants || Nancy Kanwisher || 1R03EB022754-01A1 ||
|| Ontogeny of Brainstem Arousal Networks in Human Consciousness || || 1R21HD095338-01 ||
|| MIT: How Does the Functional Organization of the Human Brain Arise in Development? || Nancy Kanwisher ||  5DP1HD091947-02 ||
|| Examining neural mechanisms of developmental dyslexia from infancy to school age || Nadine Gaab || 5R01HD065762-05 ||

== Documentation ==

[[https://docs.google.com/document/d/13FfgCtELw6mRgectR6CFok17sDDDTAddYBRGKlvQGsU/edit?usp=sharing | Weekly Meeting Notes ]]
 * Leah and Emma's notes record of weekly meetings and our "to-do"s

[[https://docs.google.com/document/d/1zwEmAP8H0UnWGsnEgoWCA9ncxegyMtVvdzBgIdsYA-o/edit?usp=sharing | (SIDS) Infant ExVivo Project Notes ]]


[[ https://docs.google.com/spreadsheets/d/13hezPafzSzOuLUAW0ZHrr64GHHfRsTT2MFAFh90wYDY/edit?usp=sharing | Ontogeny Project Cases]]
 * Demographics of each Ontogeny project case

[[ https://docs.google.com/document/d/1gi_y2v9Gklo3aWy4cpy9f821svtcfmmqdCV6ZtxAqfc/edit?usp=sharing | BabyBOLD Manual ]]
 * All information needed for the BabyBOLD project. Contains links to other relevant documentation and resources.

[[ https://docs.google.com/spreadsheets/d/1dx1b36kheabKaNN1ywKDTDMdaOLe1EmVAzyYVQ30T28/edit?usp=sharing | Gaab Data and Associated Projects]]
 * Formerly split into several google sheets, these have now been combined for all data/projects with Nadine Gaab's group. Please see first sheet on this document for full descriptions of each following sheet. Former spreadsheets have been deleted, and were named as such:
  * BabyBOLD Data Summary Sheet - Recovered copy from google sheets before Nadine's RAs moved it to Dropbox. Emma keeps track of her processing and diffusion QC here.
  * Bangladesh Data Summary sheet - Emma keeps track of processing and diffusion QC here.
  * Longitudinal Pediatric Data for Lilla and Viv - Subjects with 2+ timepoints from BabyBOLD and the Pedistroke dataset that have both mprage and diffusion
  * Gaab Projects- Structural QC - Emma's detailed QC notes for BabyBOLD and Bangladesh recons


== General Data Processing Steps and QC ==
'''STRUCTURAL PIPELINE'''

 1. Update the subjects.csh file -- harmonize with excel sheet (SUBJECTS, AGES). Also check what others are defined and change modify if needed. If not sure about some of the variables, please ask.
 2. Quickly test what has finished: yes/no
 3. For the subjects have not been processed -- send Lilla the subject ID's so that she can skullstrip them
 4. For the subjects that have been processed (Run Leah's scripts to determine the following)
  a. Does it seem that they have all the necessary files? 
  b. Does it seem that they have all the right orientation for the files? 
 5. Quickly QC the data (to make sure that the script has been properly run and it finished correctly): any *gross* errors? (any large skullstripping error? segmentation problems?)
 6. QC the data in a detailed way -- we would need to establish a set of criteria for this

'''DIFFUSION PIPELINE'''
 1. Update the subjects.csh file -- harmonize with excel sheet, relevant to diffusion scans that were done. Update variables such as DIFFUSION_SUBJECTS (or the equivalent)
 2. See whether preprocessing has been run on the data
 3. For Viviana's project, wmparc should be created -- ask me if you do not know how to do that
 4. Data QC -- again we will need to figure out how to do this as different quality data will be used for different projects

== General Packing Notes for Infant Brainstem Samples ==
Feel free to move this information to a more relevant wiki!
Brainstems for the Ontogeny project should be able to be packed in a 60ml plastic syringe for the 9.4, oriented midbrain up/ spinal cord down towards bottom of syringe. Smaller brainstems, for this project or others, that cannot be stabilized in a large falcon tube may be able to be scanned in a smaller falcon tube, stabilized inside the larger one. See photos here for an example:
{{{
/autofs/space/vault_021/users/lzollei/ExVivoInfant/Boston/RH006/pictures/packing_20190415
}}}
