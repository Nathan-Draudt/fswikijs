#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Dementia-Forecast.aspx
----
<<BR>>
<<BR>>


<<TableOfContents>>

= Dementia Forecast Tool: Prediction of PACC Scores =

See also: [[DementiaForecast]]

== Notes from JP ==
{{{
1. Create training and testing files (examples above) using PACC score instead of amyloid suvr or age. This can be greatly helped by using the SafeDemographics.xls spreadsheet (many tabs show examples of training and testing files, such as cv_age_regression). The cross-validation groups cvgrp20 should be used if all 850 subjects are included. Otherwise, another cross-validation group can be used (see examples above). In order to do a new cross-validation group, group matching must first be done (see example MATLAB scripts above).
2. Briefly adapt one of the RVM regression MATLAB files detailed above, such as: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_regression_age.m. This is done by simply switching the path to the right training files (SbjFileTrain) and output files (OutFileName).
3. Run the adapted RVM MATLAB script!
4. To create the prediction of PACC score in the testing sample, first define these three variables: SbjDir = /autofs/eris/cmet/dementiaForecast/cross/, SbjFileTest (testing file) and OutFileName (same as the one specified in MATLAB script for output files). Then run the following command in MATLAB "[pred_labels, pred_labels_cont, performance, true_labels] = RVoxM_test_surface(TestSbjFile, SbjDir, OutFileName);". Then you can check the correlation between pred_labels and true_labels!
}}}


== ADNI cognitive tests source data ==

The paper describing the ''Preclinical Alzheimer Cognitive Composite'' score [[https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4439182/|is found here]]:
{{{
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4439182/
}}}
with [[http://www.alzforum.org/news/research-news/test-battery-picks-cognitive-decline-normal-populations|backing material here]]:
{{{
http://www.alzforum.org/news/research-news/test-battery-picks-cognitive-decline-normal-populations
}}}
In our project, we hope to predict a subject's PACC score from MRI derived (FreeSurfer) measures.  As we have such measures for the ADNI data, including longitudinal data, we next need to compose the PACC score from the available cognitive tests found for each subject.  The PACC score is composed of:

 * Total Recall score from the Free and Cued Selective Reminding Test (FCSRT) (0–48 words)
 * Delayed Recall score on the Logical Memory IIa sub-test from the Wechsler Memory Scale (0–25 story units)
 * Digit Symbol Substitution Test score from the Wechsler Adult Intelligence Scale–Revised (0–93 symbols)
 * MMSE total score (0–30 points)

However, the FCSRT is not included in the ADNI dataset. In place of the FCRST, Delayed Word Recall from the Alzheimer’s Disease Assessment Scale–Cognitive Subscale is used to construct an approximation of the proposed ADCS-PACC. To more closely reflect the inclusion criteria for the A4 study, ADNI participants with Delayed Recall scores greater than 15 on the Logical Memory IIa subtest are excluded.

This means the following scores are needed, where data range is shown in parentheses:

 * Delayed Word Recall from the Alzheimer’s Disease Assessment Scale–Cognitive Subscale (0..10)
 * Delayed Recall score on the Logical Memory IIa sub-test from the Wechsler Memory Scale (0–25 story units)  '''*Note!''' subjects with a score > 15 should be excluded
 * Digit Symbol Substitution Test score from the Wechsler Adult Intelligence Scale–Revised (0–93 symbols)
 * MMSE total score (0–30 points)

The [[https://ida.loni.usc.edu/login.jsp|IDA-LONI]] website contains the ADNI data files, the starter file being DATADIC.csv.

Looking at that, which is copied to:
{{{
/autofs/eris/cmet/dementiaForecast/PACC
}}}
the mappings appear to be:

 * Delayed Word Recall:
  * {{{"ADNI1","Q4","ADASSCORES","ADAS Sub-Scores and Total Scores","Delayed Word Recall","N","2","0..10",""}}}
  * file ADASSCORES.csv has column Q4

 * Delayed Recall score:
  * {{{"ADNI1","LDELTOTAL","NEUROBAT","Neuropsychological Battery","Logical Memory - Delayed Recall <br />Total Number of Story Units Recalled:","N","2","0..25",""}}}
  * file NEUROBAT.csv has column LDELTOTAL

 * Digit Symbol Substitution:
  * {{{"ADNI1","WAISR_Score","ITEM","Item Level Data","WAIS-R: Digit symbol substitution score","N","-4","","-4"}}}
  * No file seems to contain WAISR.  However, [[https://groups.google.com/forum/#!msg/adni-data/oJK0YFRFPjo/RGgEhwbgAAAJ|a google search on this issue]] says to use DIGITSCOR in file NEUROBAT.csv

 * MMSE:
  * {{{"ADNI1","MMSCORE","MMSE","Mini Mental State Exam","MMSE TOTAL SCORE","N","2","0..30",""}}}
  * file ADNIMERGE.csv contains MMSE column

New versions of these three files {{{ADASSCORES.csv, NEUROBAT.csv and ADNIMERGE.csv}}} were sourced from https://ida.loni.usc.edu and copied to above named PACC directory.


== Calculation of composite PACC score ==

The composite PACC score is determined from its components using an established normalization method that is [[https://www.nationalmssociety.org/NationalMSSociety/media/MSNationalFiles/Brochures/10-2-3-31-MSFC_Manual_and_Forms.pdf|described here]] and referenced from the ''Preclinical Alzheimer Cognitive Composite'' [[https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4439182/|paper]]. 

  PACC Score = {Z,,Q4,, + Z,,LDELTOTAL,, + Z,,DIGITSCOR,, + + Z,,MMSCORE,,} / 4.0
  <<BR>>
  Where Z,,xxx,, = Z-score = (Score,,xxx,, - Mean,,xxx,,) / Std Dev,,xxx,,

Each of the 4 component change scores is divided by the baseline sample standard deviation of that component, to form standardized z scores. These z scores are summed to form the composite. Thus, a change of 1 baseline standard deviation on each component would correspond to a 4-point change on the composite. In the A4 study, the ADCS-PACC will be administered at baseline and at 24, 48, 72, 96, 120, 144, and 168 weeks, alternating between 3 test versions.

Z-scores involve comparing each outcome with that found in a reference population, a process called standardizing each variable. This involves a decision about which population to use as the reference to derive the means and standard deviations to create the Z-scores. The preferred method for creating Z-scores is to use test results from the baseline visit from all patients in a particular study cohort.  The reference population chosen for this experiment was the earliest visit with all 4 component scores.

A table file consisting of the result PACC scores, with component data, was created by RR ([[https://git.corticometrics.com/dementia/pacc_prediction|w/ instructions and data found on git]]), named pacc_table.csv, found in the PACC directory.  Note that the data uses the term `NL` (normal) rather than `CN` (cognitively normal).
