#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Dementia-Forecast.aspx
----
<<BR>>
<<BR>>

<<TableOfContents>>

= Dementia Forecast Tool: Amyloid Status and SUVr =

''Authors: JP Coutu, Nick Schmansky''

See also: [[DementiaForecast]]

== Origin of the data ==
 * At the time this project was started, there were 2109 AV-45 florbetapir amyloid scans that have passed ADNI QC (out of 2524 total scans)
 * Of those, 261 are from ADNI-GO and 1848 are from ADNI2
 * The lab of William Jagust at UC Berkeley has recently processed 1925 of those scans (last updated Jan 21, 2016. found on the LONI site https://ida.loni.usc.edu under 'Download Study Data, Imaging, PET Image Analysis')
 * They use !FreeSurfer ([[attachment:ADNI_UCBERKELEY_AV45_Methods_12.03.15.pdf]]) and generate frontal, temporal, parietal and cingulate SUVr as well as an average SUVr
 * The normalization is done using the whole cerebellum
 * The threshold they use on the average SUVr is 1.11 to obtain amyloid status (+/-)
 * This processed data was available in spreadsheet form ([[attachment:UCBERKELEYAV45_06_15_16.csv]]) and was used instead of the scans
 * Of the 1925 amyloid datasets, 1588 had a recon that passed QA, at either 1.5T or 3T
 * The corresponding T1-weighted images were acquired on average 20 days from the amyloid scan (max 6 months)
 * Of those there are 1032 unique subjects, with 513 with longitudinal data (2 time points) of which 43 have 3 time points
 * We limited the dataset to those who had recons at 3T only (RID > 2000)
 * Two subjects were excluded because they had their diagnosis more than a year from their scan
 * We ended up with 850 unique subjects with both a recon and amyloid data

Location of all demographic information used for all experiments can be found here:

{{{
/autofs/eris/cmet/dementiaForecast/SafeDemographics.xls
}}}


Location of all recons and thickness files used for all experiments can be found here:

{{{
/autofs/eris/cmet/dementiaForecast/cross/
}}}

== Description of the experiments ==

 * Several experiments were conducted on a variety of groups
 * The properties of each group are described in the demographic xls file above using different tabs
 * For most experiments, a cross-validation scheme was used by creating 5 matches group (train on 4 groups, test on 1)
 * The algorithm used matches by brute force in MATLAB using 10 millions permutations to find best matched groups
 * Each increasingly better match was recorded in a folder for each scheme as detailed below

The following groups were used in experiments using the following acronyms:

 * (no acronym) - full set of 850 subjects
{{{
- Demographic xls file tab: SafeList
- 5 groups of 170 subjects matched for age, sex and diagnosis
- MATLAB file for matching: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_random_match.m
- Folder with permutations: /autofs/eris/cmet/dementiaForecast/matching
- Used file permutation_20.txt
}}}

 * apoeneg - uses only the 466 individuals that are APOE-negative
{{{
- Demographic xls file tab: SafeList_apoeneg
- 5 groups of 93-94 subjects matched for age, sex and diagnosis
- MATLAB file for matching: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_random_match_apoeneg.m
- Folder with permutations: /autofs/eris/cmet/dementiaForecast/matching_apoeneg
- Used file permutation_13.txt
}}}

 * apoe33 - uses only the 389 individuals that are APOE e3/e3
{{{
- Demographic xls file tab: SafeList_apoe33
- 5 groups of 77-78 subjects matched for age, sex and diagnosis
- MATLAB file for matching: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_random_match_apoe33.m
- Folder with permutations: /autofs/eris/cmet/dementiaForecast/matching_apoe33
- Used file permutation_8.txt
}}}

 * apoe33_noad - uses only the 356 individuals that are APOE e3/e3 and do not have AD (either CN or MCI)
{{{
- Demographic xls file tab: SafeList_apoe33_noad
- 5 groups of 71-72 subjects matched for age, sex and diagnosis
- MATLAB file for matching: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_random_match_apoe33_noad.m
- Folder with permutations: /autofs/eris/cmet/dementiaForecast/matching_apoe33_noad
- Used file permutation_20.txt
}}}

 * mci - uses only the 444 individuals with MCI
{{{
- Demographic xls file tab: SafeList_mci
- 5 groups of 88-89 subjects matched for age and sex
- MATLAB file for matching: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_random_match_mci.m
- Folder with permutations: /autofs/eris/cmet/dementiaForecast/matching_mci
- Used file permutation_13.txt
}}}

 * nomci - uses only the 406 individuals that are either CN or have AD
{{{
- Demographic xls file tab: SafeList_nomci
- This dataset was used differently from the other ones.
- In this case, the Relevance Voxel Machine was trained on this sample and tested on the mci sample described above.
- For this reason, this group was not subdivided into 5 matched groups.
}}}

== Testing with RVoxM ==
 * RVoxM was tested with default parameters, using multires and with/without spatial regularization
 * Tests were performed using cortical thickness maps unsmoothed and smoothed with 10, 20 and 30 fwhm
 * Both the classification and regression algorithms were tested, with amyloid status and SUVr respectively

== Results ==

 * We present first the results obtained with the Relevance Voxel Machine (RVoxM)
 * We then present the results obtained with SVM and GLM
 * All MATLAB code used for the experiments and detailed below are stored in this folder:
{{{
/autofs/eris/cmet/dementiaForecast/matlab/
}}}

NOTE: The paths in the MATLAB scripts do not reflect the current location of the raw and processed data. However, most folders were simply moved and filenames were not altered. If someone wishes to rerun any of the analyses, only a few paths would need to be changed for the code to run without problems.

== Relevance Voxel Machine results ==

 * Results from RVoxM experiments are presented here in table form but are also recorded in this file:
{{{
/autofs/eris/cmet/dementiaForecast/Results.xls
}}}
 * Training and testing files used with RVoxM and detailed below are stored in this folder:
{{{
/autofs/eris/cmet/dementiaForecast/train_test_files/
}}}
 * RVoxM outputs are stored in this folder:
{{{
/autofs/eris/cmet/dementiaForecast/RVoxM_results/
}}}

=== Classification amyloidstatus (1:positive 0:negative) ===

 * Full set of 850 subjects

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_amyloidstatus.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_amyloidstatus_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial || With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| cv1	|| 0.5412	|| 0.5235	|| 0.5647	|| 0.5412	|| 0.5941	|| 0.6177	|| 0.5706	|| 0.5882 ||
|| cv2	|| 0.5882	|| 0.6235	|| 0.5882	|| 0.6529	|| 0.5882	|| 0.5941	|| 0.5824	|| 0.6059 ||
|| cv3	|| 0.5882	|| 0.5529	|| 0.6412	|| 0.6412	|| 0.6471	|| 0.6000	|| 0.6353	|| 0.6353 ||
|| cv4	|| 0.5471	|| 0.6176	|| 0.6000	|| 0.5941	|| 0.5824	|| 0.6412	|| 0.6647	|| 0.6235 ||
|| cv5	|| 0.5235	|| 0.5647	|| 0.5588	|| 0.6529	|| 0.6353	|| 0.6471	|| 0.6353	|| 0.6235 ||
|| Mean	|| 0.5576	|| 0.5764	|| 0.5906	|| 0.6165	|| 0.6094	|| 0.6200	|| 0.6177	|| 0.6153 ||

 * apoeneg

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_amyloidstatus_apoeneg.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoeneg_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoeneg_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_amyloidstatus_apoeneg_results
}}}

||	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
||	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
||	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| cv1	|| 0.7204	|| 0.5914	|| 0.5914	|| 0.6129	|| 0.6989	|| 0.6451	|| 0.7097	|| 0.6559 ||
|| cv2	|| 0.6129	|| 0.5161	|| 0.5699	|| 0.6344	|| 0.5376	|| 0.5591	|| 0.5591	|| 0.5807 ||
|| cv3	|| 0.5807	|| 0.5807	|| 0.5914	|| 0.6022	|| 0.6667	|| 0.6129	|| 0.6452	|| 0.5914 ||
|| cv4	|| 0.6559	|| 0.5484	|| 0.6129	|| 0.5914	|| 0.6989	|| 0.6559	|| 0.6559	|| 0.6667 ||
|| cv5	|| 0.5851	|| 0.5745	|| 0.5851	|| 0.6277	|| 0.6383	|| 0.6702	|| 0.6596	|| 0.6489 ||
|| Mean	|| 0.6310	|| 0.5622	|| 0.5901	|| 0.6137	|| 0.6481	|| 0.6286	|| 0.6459	|| 0.6287 ||

 * apoe33

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_amyloidstatus_apoe33.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoe33_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoe33_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_amyloidstatus_apoe33_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| cv1	|| 0.5769	|| 0.5769	|| 0.5385	|| 0.641	|| 0.6026	|| 0.6923	|| 0.6923	|| 0.6282 ||
|| cv2	|| 0.5769	|| 0.5385	|| 0.6539	|| 0.5897	|| 0.5641	|| 0.6539	|| 0.6539	|| 0.6539 ||
|| cv3	|| 0.6154	|| 0.5256	|| 0.6154	|| 0.5897	|| 0.6795	|| 0.6026	|| 0.7051	|| 0.6923 ||
|| cv4	|| 0.6923	|| 0.6154	|| 0.6026	|| 0.641	|| 0.6923	|| 0.718	|| 0.6539	|| 0.6667 ||
|| cv5	|| 0.5844	|| 0.5714	|| 0.5714	|| 0.6104	|| 0.6104	|| 0.6104	|| 0.5714	|| 0.5974 ||
|| Mean	|| 0.6092	|| 0.5656	|| 0.5964	|| 0.6144	|| 0.6298	|| 0.6554	|| 0.6553	|| 0.6477 ||

 * apoe33_noad

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_amyloidstatus_apoe33_noad.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoe33_noad_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_apoe33_noad_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_amyloidstatus_apoe33_noad_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| cv1	|| 0.60563	|| 0.49296	|| 0.59155	|| 0.60563	|| 0.64789	|| 0.56338	|| 0.53521	|| 0.60563 ||
|| cv2	|| 0.60563	|| 0.64789	|| 0.61972	|| 0.60563	|| 0.64789	|| 0.5493	|| 0.64789	|| 0.66197 ||
|| cv3	|| 0.61972	|| 0.50704	|| 0.50704	|| 0.61972	|| 0.53521	|| 0.6056	|| 0.61972	|| 0.57746 ||
|| cv4	|| 0.49296	|| 0.53521	|| 0.5634	|| 0.53521	|| 0.53521	|| 0.57746	|| 0.59155	|| 0.60563 ||
|| cv5	|| 0.63889	|| 0.56944	|| 0.68056	|| 0.61111	|| 0.68056	|| 0.66667	|| 0.69444	|| 0.65278 ||
|| Mean	|| 0.5926	|| 0.5505	|| 0.5925	|| 0.5955	|| 0.6094	|| 0.5925	|| 0.6178	|| 0.6207 ||

 * mci  (table not fully completed as early results showed no promise)

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_amyloidstatus_mci.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_mci_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_amyloidstatus_mci_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_amyloidstatus_mci_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| cv1	|| 0.5169	|| 0.5506	|| 	|| 	|| 0.5843	|| 0.5281	|| 	|| ||
|| cv2	|| 0.5393	|| 0.5843	|| 	|| 	|| 0.5393	|| 0.5056	|| 	|| ||
|| cv3	|| 0.427	|| 0.5393	|| 	|| 	|| 0.6405	|| 0.5843	|| 	|| ||
|| cv4	|| 0.5843	|| 0.5955	|| 	|| 	|| 0.573	|| 0.573	|| 	|| ||
|| cv5	|| 0.5568	|| 0.5455	|| 	|| 	|| 0.4659	|| 0.4886	|| 	|| ||
|| Mean	|| 0.5249	|| 0.5630	|| 	|| 	|| 0.5606	|| 0.5359	|| 	|| ||

=== Classification diagnosis ===

 * nomci (predicting amyloid status in MCI after training algorithm to distinguish AD from controls)

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_diagnosis_nomci.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_diagnosis_nomci_train.csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/classification_diagnosis_nomci_test.csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/classification_diagnosis_nomci_results
}}}

|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy	|| Accuracy ||
|| 0.5541	|| 0.5698	|| 0.5653	|| 0.6036	|| 0.6036	|| 0.5833	|| 0.5991	|| 0.6104 ||


=== Regression amyloidsuvr (range: ~ 0.8 - 2.1) ===

 * Full set of 850 subjects   (table not completed as RVoxM crashed at fwhm20 with spatial regularization)

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_regression_amyloidsuvr.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/regression_amyloidsuvr_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Correlation	|| Correlation	|| Correlation	|| Correlation	|| Correlation || Correlation	|| Correlation	|| Correlation ||
|| cv1	|| 0.2602	|| 0.2864	|| 0.3079	|| 0.2237	|| 0.2099 ||	|| 	|| ||
|| cv2	|| 0.2622	|| 0.2383	|| 0.1839	|| 0.2053	|| 0.1416 ||	|| 	|| ||
|| cv3	|| 0.336	|| 0.3413	|| 0.2096	|| 0.3128	|| 0.2416 ||	|| 	|| ||
|| cv4	|| 0.282	|| 0.3416	|| 0.3238	|| 0.1441	|| 0.2776 ||	|| 	|| ||
|| cv5	|| 0.2259	|| 0.1992	|| 0.2507	|| 0.1095	|| 0.2155 ||	|| 	|| ||
|| Mean	|| 0.2733	|| 0.2814	|| 0.2552	|| 0.1991	|| 0.2172 ||	|| 	|| ||


 * mci  (table not fully completed as early results showed no promise)

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_regression_amyloidsuvr_mci.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_mci_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_mci_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/regression_amyloidsuvr_mci_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Correlation	|| Correlation	|| Correlation	|| Correlation	|| Correlation || Correlation	|| Correlation	|| Correlation ||
|| cv1	|| 0.0247	|| 0.0452	|| 	|| 	||  ||	|| 	|| ||
|| cv2	|| 0.1562	|| 0.0645	|| 	|| 	||  ||	|| 	|| ||
|| cv3	|| 0.275	|| 0.2665	|| 	|| 	||  ||	|| 	|| ||
|| cv4	|| 0.3137	|| 0.3229	|| 	|| 	||  ||	|| 	|| ||
|| cv5	|| 0.1352	|| 0.1628	|| 	|| 	||  ||	|| 	|| ||
|| Mean	|| 0.1924	|| 0.1724	|| 	|| 	||  ||	|| 	|| ||

=== Regression age ===

 * Full set of 850 subjects   (table not completed as RVoxM crashed at fwhm20 with spatial regularization)

{{{
- MATLAB file used: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_regression_age.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_age_train_cv[1-5].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_age_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/regression_age_results
}}}

|| 	|| Unsmoothed	|| Unsmoothed	|| fwhm10	|| fwhm10	|| fwhm20	|| fwhm20	|| fwhm30	|| fwhm30 ||
|| 	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial	|| With no spatial	|| With spatial ||
|| 	|| Correlation	|| Correlation	|| Correlation	|| Correlation	|| Correlation || Correlation	|| Correlation	|| Correlation ||
|| cv1	|| 0.4389	|| 0.4198	|| 0.4408	|| 0.5043	|| 0.3722 || 0.5042	|| 	|| ||
|| cv2	|| 0.4883	|| 0.5004	|| 0.5274	|| 0.5288	|| 0.3739 || 0.5252	|| 	|| ||
|| cv3	|| 0.4395	|| 0.4494	|| 0.3427	|| 0.316	|| 0.2504 || 0.4035	|| 	|| ||
|| cv4	|| 0.5551	|| 0.5271	|| 0.4586	|| 0.4872	|| 0.4279 ||	|| 	|| ||
|| cv5	|| 0.4645	|| 0.5067	|| 0.419	|| 0.3757	|| 0.2805 ||	|| 	|| ||
|| Mean	|| 0.4773	|| 0.4807	|| 0.4377	|| 0.4424	|| 0.3410 ||	|| 	|| ||


=== Summary of these results ===

 * We get a maximum of 62% accuracy using RVM to predict amyloid status from cortical thickness.
 * We get a maximum of 56% accuracy using RVM to predict amyloid status only in individuals with MCI (worse)
 * I trained RVM to distinguish between AD and controls, and tested in MCI to see if this predicted amyloid status. It did not do better than 61% with/without smoothing and with/without spatial regularization.
 * I tried RVM in APOE negative individuals only and it does 65% at best, a bit better than the previous 62% in everyone
 * However, assuming all individuals who are APOE-negative are also amyloid-negative, we get a better accuracy of 67%.
 * I tried RVM in APOE E3/E3 individuals only and it does 66% at best
 * We get a maximum correlation of 0.28 between RVM cortical thickness and amyloid SUVR
 * We get a maximum correlation of 0.20 between RVM cortical thickness and amyloid SUVR only in individuals with MCI (worse)
 * I also tested RVM to predict age and obtained correlations of ~0.50 (as expected from a mixed group of controls, MCI and AD)

The following results are obtained by training RVM on 3 of the 5 cross-validation groups, fitting a logistic model (amyloid status) or GLM (amyloid SUVR) on the 4th group and testing on the 5th group to obtain accuracy/correlation. Results from models without RVM are simply fitted on 4th group and tested on 5th group. Overall the result represents the average of the results for the 20 possible pairs for 4th and 5th group.

{{{
- MATLAB file used first for RVM: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_regression_amyloidsuvr_3.m
- MATLAB file used second for combination with GLM: /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_suvr_rvm_glmfit.m
- Training files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_3_train_cv[1-10].csv
- Test files: /autofs/eris/cmet/dementiaForecast/train_test_files/regression_amyloidsuvr_test_cv[1-5].csv
- RVoxM outputs: /autofs/eris/cmet/dementiaForecast/RVoxM_results/regression_amyloidsuvr_3_results
- Data used in combination of RVM and GLM: /autofs/eris/cmet/dementiaForecast/other/data_for_linear_models.csv
}}}

 * APOE status used alone leads to an accuracy of 72% in identifying amyloid status, and adding any of the following does not improve classification past 72%: RVM, SVM, any volumetric data mentioned earlier, education, age. (sadly)
 * In terms of regression, correlation between estimated SUVR using APOE alone and actual amyloid SUVR is 0.43 (pretty good).
 * Adding hippocampal volume to APOE status, the correlation improves to 0.51
 * Adding RVM to APOE status, the correlation is a bit lower at 0.47
 * Using hippocampal volume, RVM and APOE status, the correlation is 0.52
 * No other combination I tried had higher correlation.

This means that APOE status alone makes a very good job at predicting amyloid as measured by PET, more than
anything cortical thickness can do on its own. The value of adding RVM cortical thickness is less than simply
adding hippocampal volume, and the benefit of combining all three is marginal. This benefit is only seen when
trying to estimate amyloid SUVR, as nothing added to APOE really improves the identification of amyloid status
(+/-).

== SVM and GLM experiments ==

MATLAB files used for these experiments are found here:
{{{
- /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_suvr_glmfit_only.m
- /autofs/eris/cmet/dementiaForecast/matlab/amyloidadni_classification_svm_only.m
}}}

ASEG and APARC tables used for these experiments are found here:

{{{
- /autofs/eris/cmet/dementiaForecast/tables
}}}

Other useful files for these experiments are found here:
{{{
- /autofs/eris/cmet/dementiaForecast/other
}}}

 * We get a maximum of 66% accuracy using a linear SVM of (hippocampal volume, total white matter volume, ventricular volume, white matter lesion volume and cortical thickness in AD signature regions).
 * Simply combining soft scores from RVM and linear SVM, we get an accuracy of 65%, so no improvement
 * I also tried a linear SVM with various combinations of aseg (volume) and aparc tables (thickness, area, meancurv) using everyone, APOE-negative individuals only, or APOE E3/E3 individuals only. Of all cases, the highest accuracy I get is 69% in APOE E3/E3 individuals using the aparc thickness tables.
 * However, simply using age, education and the logwmsa (logarithm of the volume of white matter lesions divided by total white matter volume), we get an accuracy of 70%.
 * Similarly, simply using age, education and hippocampal volume, we get an accuracy of 67%.
