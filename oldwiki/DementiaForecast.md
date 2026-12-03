#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

''Authors: JP Coutu, Nick Schmansky, Rolf Russell''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Dementia-Forecast.aspx
----
<<BR>>
<<BR>>


<<TableOfContents>>

= Dementia Forecast Tool =

The 'dementia forecast' tool is software developed under the NIH-NIA STTR Phase I grant: [[https://projectreporter.nih.gov/project_info_description.cfm?aid=9046797&icde=26893973|A Structural Brain MRI Dementia Forecast Tool, 1R41AG052246-01]]. The proposal is to build software tools that will predict amyloid status and forecast future clinical progression toward AD dementia. The tools, which examine measures derived from an MRI scan, will be invaluable for pre-screening, stratifying, and tracking individuals recruited for preclinical AD trials, and will offer substantial cost savings by reducing the number of PET scans necessary to identify amyloid-positive cognitively normal individuals.  The Aims are as follows:

 * Aim 1: Develop tools to predict Aβ status and forecast dementia-associated clinical decline from sMRI.
  * Subaim 1.1: Implement, cross-validate, and compare ML algorithms that predict Aβ status from sMRI data in ADNI CNs. Conduct independent validation on HABS CN subjects. Deliverable: A module that will compute an amyloid status prediction from signatures in FS-derived morphological measurements to minimize the need for costly, invasive and time-consuming PET scans and lumbar punctures.
  * Subaim 1.2: Develop a novel RVoxM algorithm to take advantage of longitudinal neuroimaging data. Train this algorithm on longitudinal ADNI imaging data to predict future (e.g., in 24 months) [[https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4439182/|Preclinical Alzheimer Cognitive Composite (PACC) scores]] from baseline sMRI scans of CN subjects. Conduct independent validation of HABS data. Deliverable: A module that will predict PACC scores from signatures in FS-derived morphological measurements.
 * Aim 2: Develop a production-quality prototype tool suitable for evaluation by commercial interests.
  * Subaim 2.1: Conduct tool development following ISO-13485 procedures in-place within CorticoMetrics. To expedite commercial adoption, following Quality System processes meeting FDA 21 CFR Parts 11 and 820 will produce artifacts (e.g., document trails and Verification and Validation tests) that are ultimately required by a CRO and/or an FDA 510(k) or PMA submission.
  * Subaim 2.2: Port existing Matlab-based components to C++.

The accomplishment of these aims is documented below in Tasks and Status sections.  The people involved are: NS - NickSchmansky, MS - MertSabuncu, JP - JeanPhilippeCoutu, DS - DavidSalat, RR - !RolfRussell.  Project data is stored here under 'cmet' and 'fsdev' perms:
{{{
/autofs/eris/cmet/dementiaForecast
}}}


== Amyloid Status Prediction ==

See [[DementiaForecastAmyloidStatus]]

== PACC Score Prediction ==

See [[DementiaForecastPaccPrediction]]


== Future directions ==

 * T2 and FLAIR data were downloaded for each subject and were passed on to Emily Lindemer for white matter segmentation
 * The idea is that regional lesion volume may be informative and could be used in predicting amyloid positivity
 * Furthermore, Emily's tool provides a quantitative value of white matter damage for each voxel in the brain and that measure could be useful as well

= References =
 * [[http://www.ncbi.nlm.nih.gov/pubmed/26968515|Amyloid negativity in patients with clinically diagnosed Alzheimer disease and MCI]]
 * [[http://www.ncbi.nlm.nih.gov/pubmed/26135108|Optimal Target Region for Subject Classification on the Basis of Amyloid PET Images]]
 * [[http://www.alzforum.org/papers/predictors-amyloid-accumulation-population-based-study-cognitively-normal-elderly-controls|Predictors of Amyloid Accumulation in a Population-Based Study of Cognitively Normal Elderly Controls]]
 * [[http://www.alzforum.org/news/conference-coverage/miami-age-and-amyloid-what-has-apoe-got-do-it|Miami: Age and Amyloid—What Has ApoE Got to Do With It?]]
