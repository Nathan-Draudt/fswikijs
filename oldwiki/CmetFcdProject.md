#acl CmetFcdGroup:read,write,delete,revert All:
''This page is readable only by those in the CmetFcdGroup.''

See also: FcdNrudk and FcdFleni and FcdWorkflow

= CorticoMetrics/MGH FCD Project =
<<TableOfContents>>

== Overview ==
The '''FCD Project''' is work conducted by LCN/MGH, subcontracted by !CorticoMetrics, to fulfill, in part, the aims of two grants, awarded to !CorticoMetrics.

=== R41-NS083101 Phase I STTR (NIH-NINDS) ===
 * [[https://projectreporter.nih.gov/project_info_description.cfm?aid=8590833&icde=29123884|"A Visualization Tool for the Computer-Aided Diagnosis of Focal Cortical Dysplasia"]] - project period: 9/15/2013 - 2/28/2015

 * Aim 1: Develop a GUI software tool for use by neuroradiologists in a new diagnostic work-flow
  * Subaim 1.1: Perform a use-case analysis of the work-flow currently followed by neuroradiologists in diagnosing FCD during examination of patient imaging, and specify a new work-flow incorporating the display of FCD biomarkers output by freesurfer. Deliverable: A requirements document.
  * Subaim 1.2: Develop a GUI software tool that meets the requirements specified in subaim 1.1. In concert with neuroradiologists, iterate through a cycle of development and assessment until Drs. Grant and Stufflebeam are satisfied with the tool and work-flow. Deliverable: A working GUI software tool that will be capable of presenting surface-based information such as cortical thickness together with volumetric visualizations to provide an integrated and comprehensive assessment of brain morphometry.
  * Subaim 1.3: Compare the accuracy of diagnosis with and without the GUI tool by having Drs. Grant and Stufflebeam use the new GUI tool to label 20 datasets with the new GUI tool and 20 without. Each set of 20 will be comprised of 10 subjects with histopathologically confirmed Type II FCD and 10 with non-FCD derived epilepsy. Deliverable: Measures of speed and accuracy of diagnosis with the GUI tool including the time/case, as well as an ROC analysis of sensitivity and specificity of lesion detection.

 * MGH "Statement of Work": As part of the proposed project, we will optimize multivariate classification procedures that take information derived from FreeSurfer anatomical models and compute a lesion score that can be interpreted as the probability that a given point in the cortex is part of a focal cortical dysplasia. We will turn the source code for these tools over to Mr. Nick Schmansky at CorticoMetrics and help him integrate it into an easy-to-use visualization environment suitable for direct use by clinical neuroradiologists. In addition, we will facilitate the transfer of retrospectively collected and anonymized imaging data and manual labelings of lesions on 20 subjects from each of MGH and Childrens Hospital Boston (CHB). These datasets will be comprised of 10 patients with non-FCD-derived epilepsy and 10 with histopathologically confirmed Type II FCD from each hospital, resulting in 40 total subjects.

=== R44-NS083101 Phase II SBIR (NIH-NINDS) ===
 * [[http://projectreporter.nih.gov/project_info_description.cfm?aid=8903251&icde=0|"Computer-aided detection of focal cortical dysplasias"]] - project period: 5/1/2015 - 4/30/2018

 * Aim 1: Continue development and assessment of FCD CAD functionality
  * Subaim 1.1: Database of 100 manually labeled FCDs
  * Subaim 1.2: Feature extraction
  * Subaim 1.3: Transmantle trail modeling
  * Subaim 1.4/1.5: Optimal classifier

 * MGH "Statement of Work": ￼As part of the proposed project "Computer-aided detection of focal cortical dysplasias", we will research and develop software that will optimize multivariate classification procedures that take information derived from the processing of T1 structural images by the FreeSurfer software package which creates anatomical models, and compute a lesion score that can be interpreted as the probability that a given point in the cortex is part of a focal cortical dysplasia (FCD). In addition, we will facilitate the transfer of retrospectively collected and anonymized imaging data and manual labelings of lesions of up to 100 subjects from MGH and Boston Children's Hospital (CHB). We will also develop a means to transfer a 'slice prescription' for a cortical FCD plane to a Siemens MRI scanner such that the scan is oriented in the plane of the FCD. We will periodically deliver to Nick Schmansky of !CorticoMetrics the developed code and will supply a copy of the complete code and any data necessary to run the code at the completion of the project.

=== Tasks ===
For both grants, the aims and work statements can be organized around the following main tasks conducted by LCN:

 * Dataset collection
 * Dataset labeling
 * Dataset analysis
 * Deliverables

The people tasked, by grant phase:

 * Phase I: NS - Nick Schmansky, BF - Bruce Fischl, SS - Steve Stufflebeam, EG - Ellen Grant, EY - Edward Yang, ME - Maritza Ebling, AS - Allison Stevens, NR - Nathaniel Reynolds, SK - Sita Kakunoori, KR - Kallirroi Retzepi, AM - Allison Moreau, BC - Bill Copen, RG - Randy Gollub
 * Phase II: NS - Nick Schmansky, BF - Bruce Fischl, SS - Steve Stufflebeam (MGH neuroradiologist), EG - Ellen Grant (Childrens neuroradiologist), EY - Edward Yang (Childrens neuroradiologist), BC - Bill (William) Copen (MGH neuroradiologist), IA- Iman Aganj, AM - Allison Moreau, AS  - Allison Stevens, DW - Dan Wakeman (postdoc w/ Steve), EB - Ethan Beattie (Summer '16 intern)

'''Note: in the task sections to follow, because phase I and phase II tasks are nearly identical, differences between phase I and II are noted only when necessary.'''

----
== Dataset Collection ==
A dataset of MR images for XX subjects is needed, meeting these specs:

 * YY subjects with histopathologically confirmed Type II FCD
 * ZZ subjects with non-FCD derived epilepsy
 * From MGH and Children's Hospital Boston
 * Age and gender: over 8 is best, gender does not matter
 * T1 structural (MPRAGE, 1mm-iso)
 * T2-FLAIR optional (ideally 1mm-iso, but thick-slice should be included in the dataset)

where:
||Phase: ||XX ||YY ||ZZ ||
||I ||40 ||20 ||20 ||
||II ||150 ||100 (80 CHB, 20 MGH) ||50 ||




In the process of gathering this dataset, we also want to be able to fill-in this statement: "In the date range from A to B, X number of patients were identified as epileptic, and of those patients Y (Z%) were identified with pathologically confirmed Type II FCD"

=== Status notes- Phase I ===
 * 25Sept2013(NS) - NS spoke with ME about current status, informed of problems accessing databases and difficulties in scoping subjects, details to follow...

 * 30Sept2013(NS) - NS spoke with ME: best-case retrieval time from RPDR is two-weeks, but typical is much longer due to inability to know what cases are FCD.  Nathaniel Reynolds of R.Gollubs group might have a set we can query.

 * 02Oct2013(NS) - email from SS: "For these cases, it might make sense to work backwards from the pathology and/or radiology reports. You'd look for words cortical dysplasia in the reports. They are usually then classified as focal cortical dysplasias, then can be subclassified as ‎Palmini types (I, II, IIb, etc) or the newer classification termed ILAE (FCD type I, II, IIb, etc).  This could also be in the neurology note, but the pathology proven cases should be key for this study. If you're looking for the keywords see the paper describing the FCD classification scheme Blumcke et al.  Epilepsia, 52(1):158–174, 2011.  I can send a pdf to anybody who would like it. The ICD 9 codes there are not specifically for FCDs, but the codes are typically localization related (focal) epilepsy and all the refractory epilepsy types (345, 345.4, 345.5, 345.81, 345.91 are the ones that usually go to surgery). However, these are more general codes for epilepsy, with only a fraction are FCDs. They are often mis-coded -- so the pathology and radiology reports are likely the most fruitful."

 * 03Oct2013(NS) - email from SS: "For the project, I think the primary goal is to find pathologically proven FCDs.  If that is correct, I would first find these patients using the surgical pathology notes (I think this is your net casting 1).  This is a relatively focused query and wouldn't take too long--but that's something Randy G might be able to answer. Then verify in the pathology reports that this was actually diagnosed and then which FCD classification was used (your net casting 2), and finally find out which one of these subjects have the needed MRI images (just as you said for net casting 3).  The RPDR would generate the patients MRN with the path-proven FCDs, this should be a relatively small number of subjects and it might be easier to directly query the PACS system of these patients to visualize the MRIs rather than RPDR."

 * 03Oct2012(NS) - email from KR: "The way we have been working with RPDR and clinical data so far is (if I put it in "net casting" terms) the following:
  * Net #1: The RPDR query ( = in essence a list of inclusion and exclusion criteria), which provides us with, amongst a plethora of other information, the patients' a. Diagnosis names/Codes tables, b. Radiology reports and c. Medical notes. For our work so far we have preferred to have more relaxed criteria at this stage - so as to get as much information at once from RPDR - and filter in detail further down the road.
  * Net #2: The three sources of information stated above (a, b, c) are the places we will look into in order to isolate a cohort that has a specific pathology. Most likely, a "patient review" step will take place as well at this point, where patients with other comorbidities are excluded.
  * Net #3: With a list of MRNs at hand, we request those patients' DICOM series from the MGH PACS. We will guide you in detail as to how to do that.

 * 08Oct2013(NS) - email from EG providing ICD9 codes for FCD patients: [[http://www.cms.gov/medicare-coverage-database/staticpages/icd-9-code-lookup.aspx?KeyWord=epilepsy&bc=AAAAAAAAAAAQAA==&#|(see this CMS.gov page)]]
  * 345.40      LOCALIZATION-RELATED (FOCAL) (PARTIAL) EPILEPSY AND EPILEPTIC SYNDROMES WITH COMPLEX PARTIAL SEIZURES, WITHOUT MENTION OF INTRACTABLE EPILEPSY
  * 345.41      LOCALIZATION-RELATED (FOCAL) (PARTIAL) EPILEPSY AND EPILEPTIC SYNDROMES WITH COMPLEX PARTIAL SEIZURES, WITH INTRACTABLE EPILEPSY
  * 345.50      LOCALIZATION-RELATED (FOCAL) (PARTIAL) EPILEPSY AND EPILEPTIC SYNDROMES WITH SIMPLE PARTIAL SEIZURES, WITHOUT MENTION OF INTRACTABLE EPILEPSY
  * 345.51      LOCALIZATION-RELATED (FOCAL) (PARTIAL) EPILEPSY AND EPILEPTIC SYNDROMES WITH SIMPLE PARTIAL SEIZURES, WITH INTRACTABLE EPILEPSY
  * 345.60      INFANTILE SPASMS WITHOUT INTRACTABLE EPILEPSY
  * 345.61      INFANTILE SPASMS WITH INTRACTABLE EPILEPSY
  * 345.70      EPILEPSIA PARTIALIS CONTINUA WITHOUT INTRACTABLE EPILEPSY
  * 345.71      EPILEPSIA PARTIALIS CONTINUA WITH INTRACTABLE EPILEPSY
  * 345.80      OTHER FORMS OF EPILEPSY AND RECURRENT SEIZURES, WITHOUT MENTION OF INTRACTABLE EPILEPSY
  * 345.81      OTHER FORMS OF EPILEPSY AND RECURRENT SEIZURES, WITH INTRACTABLE EPILEPSY
  * 345.90      EPILEPSY UNSPECIFIED WITHOUT INTRACTABLE EPILEPSY

 * 09Oct2013(NS) - email from AS: cases Paul Caruso identified as having dysplasias: FCD-AA226.20060216, FCD-KE037.20080223, FCD-WHM955.20080109/label/fcd.label, FCD-VS562.20080219/label/sms_fcd.label;  ME pursuing getting MRNs and SK pursuing getting IRB amended with date earlier than 2009 to cover this an other data

 * 28Oct2013(NS) - ME received first set of data back from first RPDR query.  physician notes not included though so determination of fcd will not be possible, but exclusion based on other criteria will be possible with this set. data put here: {{{/autofs/cluster/p41/fcd_cmet/rpdr_data/ (originally on eris)}}}

 * 29Oct2013(NS) - ME received scripts from NR to create sql file from a directory of rpdr record.  scripts put here: {{{/autofs/cluster/p41/fcd_cmet/rpdr_data/}}}  the file rpdrtablecontraints.rb needed modification to add 'Record'

 * 31Oct2013(NS) - ME submitted a new RPDR query using MRNs from the 2010 Copen data.  Results placed here: {{{/autofs/cluster/p41/fcd_cmet/rpdr_data/copen_mrns}}}, mi2b2 requested.

 * 27Nov2013(NS) - SK received accepted IRB revisions: NS removed as Partners staff, FDA usage removed, earliest retrieval date is now 1/2005 (was 1/2009).

 * 11Dec2013(NS) - NR rewrote RPDR scripts in python and put on github
  * https://github.com/nareynolds/rpdr.py
  * https://github.com/nareynolds/dicom_manager.py.

 * 13Dec2013(NS) - [[http://www.martinos.org/lab/mi2b2|mi2b2 workbench]] received for Copen data, copied here: {{{/autofs/cluster/p41/fcd_cmet/rpdr_data/copen_mrns}}}, and installed on macbook pro 'lion' under user login account name 'fcd' in directory 'copen' on desktop.  dicom retrieval started.

 * 16Dec2013(NS) - pathology reports for copen_mrns are found in file ME871_100913111228534657_MGH_Pat.txt in dir {{{/autofs/cluster/p41/fcd_cmet/rpdr_data/copen_mrns}}}.  Only three MRNs of pathology-confirmed FCD identified from that list that have MRIs found in mii2b2 workbench (nine other FCD MRNs either did not have MRIs or MRI was after excision).  also, SMB access to the fcd_cmet directory was setup so that on the Mac, Connect to Server will work for {{{smb://gpfs08.nmr.mgh.harvard.edu/p41}}}

 * 8Jan2014(NS) - mii2b2 workbench for the epilepsy/mri query (7000+ subjects) received on Dec 24th.  On Jan 8, copied to Mac laptop 'lion' in 'epil_mri' directory on desktop.  unfortunately, the pathology and radiology reports are not accessible through the links they provided, so we still cannot identify which subjects in the 7000+ list are FCDs.

 * 10Jan2014(NS) - ME received pathology and radiology reports.  NS and ME independently examined pathology reports and identified the same 17 MRNs with confirmed FCDs.  files named 'pathology_fcd_notes_nicks.txt' and 'pathology_fcd_notes_maritza.txt'.

 * 12Jan2014(NS) - dicoms for 17 subjects in 'epil_mri_query' search and 3 subjects in the 'all_copen_query' search are now in directories named 'mi2b2_dicoms' under {{{/autofs/cluster/p41/fcd_cmet/}}}{{{rpdr_data}}}.  next step is to determine if decent structurals exist for each, and put in {{{/autofs/cluster/p41/fcd_cmet/subjects}}} with notes in file 'subjects.xls'.  note that 2 of the copen subjects are in the 'epil_mri_query' search, so there appear to be 18 unique path-confirmed fcd cases.

 * 14Jan2014(NS) - all mi2bi_workbench stuff on the laptop 'lion' was deleted (Secure Empty Trash).

 * 16Jan2014(NS) - 46 time-points of fcd data gathered into {{{/autofs/cluster/p41/fcd_cmet/}}}{{{rpdr_data/epil_mri_query/mri_data}}}.  there are 18 unique subjects but only 7 are explicitly type II, but four additional appear to be type II per the description in radiology report.  key.xls file created to map subject id to mrn.  owned by new 'fcd' group.

 * 20Jan2014(NS) - NS recon'ing all timepoints, ME de-identifying the dicoms, NS emails EY who will dig-up a few cases at Childrens and will label them with our help.

 * 21Jan2014(NS) - created script create_dicomlog_from_unpacklog to create dicoms.log which has dimensions and voxel sizes, to make it easier to pick T1 and T2's

 * 28Jan2014(NS) - dicoms in all_copen_query and epil_mri_query are anonymized.  subjects with mprage/spgr used to create freesurfer subjects in fcd_cmet/subjects dir.  10 subjects selected for SS. awaiting 10 subjects from EY.

 * 28Jan2014(NS) - note from SS on which dicoms are needed for labeling: "I would like to have the dicoms.  I would extract all T2 scans available plus the mprage. Also any plus gad mprage scans would also be useful.  For clinical identification, the T2 scans, including conventional FLAIR images, are needed and if there are more than one plane of section, get them all.  Often there are coronal and axial T2 scans, including T2 FSE and FLAIR.  It's too bad that there are so few SPACE FLAIR scans, but I can use whatever you can get."

 * 6Feb2014(NS) - the 14 selected subjects have been recon'd and fcd processed.  SS will be reviewing and labeling them (w/o fcd-detection knowledge).

 * 26Feb2014(NS) - laptop loaded with 13 MGH subjects delivered to EY to evaluate freeview and label FCDs.

 * 10Mar2014(NS) - EY finished MGH labeling and freeview eval.  reports found on google drive, Engineering/FCD_P2_Project, EdYang*.doc/.xls

 * 27Mar2014(NS) - SS finished labeling, put here: {{{/space/spike/1/users/sms/fcd}}}  for subjects FCD_002_D, FCD_007_C, FCD_009_B, FCD_010_B, FCD_013_B, FCD_014_B, FCD_015_C - Two right frontal fcd's. Marked as fcd_1.label and fcd_2.label, FCD_016_A, FCD_017_A - There is a cystic lesion in the hippocampus, but no cortical lesions.  Proabably not a great case for your method, FCD_012 - negative; all these labels copied to label dirs in {{{/autofs/cluster/p41/fcd_cmet/subjects}}} and renamed to fcd_ss.label to distinguish from EY labels).

 * Mar2014(NS) - EY finished labeling 15 CHB FCD subjects and RP transferred them to MGH ({{{/autofs/cluster/p41/fcd_cmet/CHB_subjs}}}).  SS labeled 12 subjects.  NS collected 23 non-FCD controls.  All subjects recon'd ({{{/autofs/cluster/p41/fcd_cmet/subjects}}}).  'Hit rate' report found on CorticoMetrics google drive in Engineering/FCD_P1_Project/FCD_P1_results.gsheet.  Phase II grant proposal contains summary description of evaluation (in google docs Grants/FCD_CAD_STTR_PHASE_II).

 * 6Apr2014(NS) - STTR submitted

 * 29Apr2014(NS) - EY finished labeling 8 MGH FCD subjects: FCD_002_D, FCD_003_B, FCD_005_A, FCD_009_B, FCD_010_B, FCD_014_B, FCD_015_C, FCD_016_A, where for each subject these label files where created: axmask.mgz, cormask.mgz, sagmask.mgz, mask_adds.mgz, mask_muls.mgz.  mask_adds is ax/cor/sag added together, _muls is multiplied. mask_muls.mgz gives the best label.  files found in mri dir of each subject, and fcd_mask.mgz was created from mask_muls.mgz via the script mask_to_label.csh (mri_vol2vol and mri_cor2label) and from fcd_mask.mgz the file label/fcd_ey.label is created (_ey to distinguish from SS labels). EY's labels intersect with SS's label except for FCD_014, where EY's label was very close to SS (but EY's did not intersect the freesurfer fcd label).

 * 16Jan2015(NS) - All files with any MRN or patient data were deleted from {{{/autofs/cluster/p41/fcd_cmet/rpdr_data}}}. This amounted to deleting the directories 'all_copen_query' and  'epil_mri_query'.  A list of the files found in those directories was saved to the files 'all_copen_query_FILELIST.txt' and 'epil_mri_query_FILELIST.txt'.

=== Status notes - Phase II ===
 * 10Oct2015 (AM) - Nathaniel Reynold removed as study staff from IRB.

 * 27Oct2015 (AM) - Ani submitted an IRB amendment to allow data collection back to 2002 (was 2005).

 * 03Nov2015 (AM) - IRB amendment with date change was approved.

 * 21Jan2016 (AM) - AM asked BF to grant her access to the RPDR. Only faculty members can "sponsor" non-faculty members to gain access to the RPDR.

 * 22Jan2016 (AM) - NS asked BF how many control subjects we wanted for phase II. the research strategy didn't say. we had 31 controls from phase 1, who were epilepsy patients who didn't have FCD. BF said "I don't know how good they will be as controls if they have  epilepsy. Still, I guess that does reflect the difficulty of diagnosis, so  50 would be good"

 * 21Jan2016 (AM) - Bruce couldn't figure out granting AM access to the RPDR so he asked Randy Gollub to give AM access. Randy added AM to her workgroup on 1/29/16, but Randy couldn't be added to FCD IRB yet because a CITI certification expiration held up any amendments. AM waiting for Randy to be added to IRB before accessing RPDR.

 * 22Jan2016 (AM) - Lilla Zollei was added to the IRB. Lilla is interested in working on FCDs in pediatric data.

 * 26Jan2016(AM) additonal notes on choosing subjects from Google Drive:
  * From Edward Yang: “There are many patients who have either nonlesional or mesial temporal sclerosis based epilepsy which are probably appropriate for your control group. Pathology proven cases are a little more challenging--particularly if you are looking for FCD IIb specifically.“

  * “As may have been discussed previously, you may find some utility in throwing in some tuberous sclerosis patients (ICD 759.5): the tubers in their brains have the identical morphology (as I understand also the same appearance histologically) to the FCD IIb you are interested in. However, maybe the downside is that their brains are so loaded with lesions that your software may find this hard to deal with.”

  * From Steve Stufflebeam: “The ICD 9 codes there are not specially for FCDs, but the codes are typically localization related (focal) epilepsy and all the refractory epilepsy types (345, 345.4, 345.5, 345.81, 345.91 are the ones that usually go to surgery). However, these are more general codes for epilepsy, with only a fraction are FCDs. They are often miscoded -- so the pathology and radiology reports are likely the most fruitful.”

 * 08Feb2016(NS) - the directory 'Phase_I_Notes' was created in {{{/autofs/cluster/p41/fcd_cmet/subjects}}} and contains information pertaining to the final analysis.  Of interest:
  * FCD_results_Mar2014.pdf - has a listing of the 23 subjects used in the analysis and hit/miss counts.  these are the MGH and CHB subjects declared in scripts/subjects.csh
  * subjects_fcd_MGH.xls - table of details on 13 subjects found at MGH, although many were excluded from analysis because they weren't fcd type ii or other reasons.
  * !EdYangSubjNotes_27Mar2014_NJScopy.xlsx - Ed's notes on his reading of the MGH subject data
  * !SteveStufflebeamNotes_27Mar2014.txt - Steve's comments on the tool, and his reading of the MGH subject data
  * !EdYangReport_03Mar2014.pdf - Ed's comments on the tool
  * and !SteveStufflebeam Notes

 * 08Feb2016 (AM) - Randy Gollub was added to FCD IRB. AM can now access RPDR.

 * 08Feb2016 (AM) - AM and NS discussed criteria for Phase II RPDR query. For now, going to keep Phase I subjects to prevent duplicating work it took to identify and label those subjects. To prevent unknowingly having duplicate scans, new query will search: path-confirmed FCDs between 2002-2005 ("Phase 0"- IRB was extended in Fall 2015 to go back to 2002) and all FCDs (pathologically and radiologically confirmed) since November 2013 (when Phase I RPDR query was completed). Path-confirmed FCDs from Phase I were all resected (otherwise couldn't be path-confirmed) so even if the same subjects have new FCDs after 2014, that's ok. It is still a new FCD for the algorithm to have to detect.

 * 01Mar2016 (AM) - RPDR query:
  * Phase 0 (2002-2005):
   * "Head, Face and Neck" MRI = 20,411 +/- 3 patients
    * "Head, Face and Neck" located under "Radiology Tests -> Magnetic Resonance Imaging -> Head, Face and Neck"
   * "Head, Face and Neck" MRI + "Epilepsy and recurrent seizures", timing model- independent of visit =1,605 +/- 3 patients
    * "Epilepsy and recurrent seizures" located under "Diagnosis (ICD10 - includes ICD9 codes) -> Episodic and paroxysmal disorders (G40-G47) -> Epilepsy and recurrent seizures"
   * "Head, Face and Neck" MRI + "Epilepsy and recurrent seizures", timing model- same visit = <3 patients
  * Phase II (11/2013-1/2016):
   * "Head, Face and Neck" MRI = 47,911 +/- 3 patients
   * "Head, Face and Neck" MRI + "Epilepsy and recurrent seizures", timing model- independent of visit = 4,737 +/- 3 patients
   * "Head, Face and Neck" MRI + "Epilepsy and recurrent seizures", timing model- same visit = <3 patients
  * NOTES:
   * Group 1= "Head, Face and Neck", Group 2= "Epilepsy and recurrent seizures"
   * not sure if that number is unique # of patients w/ MRI scans or total # of scans, including multiple scans per same person
    * info under "Analyze Query Structure" said "Counts are the number of records in the database associated with the query item. Counts do not represent the number of patients that have a record associated with the query item." so it looks like it's total # of scans
   * can constrain diagnosis or procedure query item by its priority in a visit: principal diagnosis, secondary diagnoses, admission diagnoses. default is return all 3.
    * not sure if principal diagnosis means as a result of radiology reading from that scan. probably not worth using this to filter.
   * same visit is determined by billing system. events that come from different billing systems will never be recognized as occuring in the same encounter. lab tests don't come from a billing system and therefore are never included in an encounter.

 * 09Mar2016 (AM) - BF, NS, AM, SS, and DW met to discuss dataset identification/RPDR query criteria. DW going to help on project now.

 * 24Mar2016 (AM) - RPDR query continued. after meeting with BF, SS, and NS, we decided to use the new clinical notes search mechanism
  * Phase II (11/2013- 3/2016):
   * Pathology search for "focal cortical dysplasia, FCD, dysplasia" and selected brain MRI categories = 398 patients +/- 3
   * detailed data requested- demographic data, diagnoses, radiology tests, discharge summaries, operative notes, pathology reports, radiology reports, excluded Partners employees (not sure if that requires special IRB approval)
    * NOTE- did not request "Identifying Patient Information" on Step 9 b/c that included names and addresses which we didn't have checked off on the IRB. however, all identified data sets (requested in step 8) return MRNs.

 * 28Mar2016 (AM) - Phase II RPDR query identified data set results received. downloaded and decrypted on "sleet" (under password protected username). files saved in folder "PhaseII_RPDR_query_results" on desktop.

 * 09Apr2016 (AM) - AM began searching path notes text file "BRF2_20160324_160158_MGH_Pathology_Notes.txt" in "PhaseII_RPDR_query_results" folder
  * no instances of "FCD"
  * a few instances of "focal cortical dysplasia"
  * decided to search through all instances of "dysplasia", marking the number of records viewed for IRB
  * copied text of cases into file ~/Documents/Path_Notes_findings

 * 22Apr2016 (AM) - AM finished searching path notes
  * went back and checked all brain cases (searching "brain") to make sure didn't miss any FCD cases. copied over even non-FCD cases in case we want to use as negative cases for training algorithm (didn't copy over brain cancer cases- asked NS if should. waiting for response)
  * confirmed had already included all cases with following keyterms in path notes in "Path_Notes_findings" from "dysplasia" search
   * "focal cortical dysplasia"
   * "balloon"
  * checked and no instances of "mantle"
  * Summary of results:
   * # confirmed cases- 2
   * # potential cases- 8
   * # NOT FCD cases- 10

 * 26Apr2016 (AM) - DW reviewed results with SS: "He(SS) agreed with us (DW + AM) on our assessment i.e. that we  have two cases (1 + 10; 16 doesn't work since it is TSC). He pulled up  the MRIs and it looked like one may be problematic, but I thought you  might be able to find better things than Steve found in a quick dicom pull."

 * 27Apr2016 (AM) - AM submitted more detailed data requests for different key word combinations in the path reports to make sure nothing was missed in the initial search above: "dysplastic" and "brain"; "transmantle" and "brain"; "balloon" and "brain"; "disorganized cortex"

 * May2016 (AM): AM read through different key word search results and generated lists of potential cases (Path_Notes_findings.txt) in each keyword search subdir under PhaseII_RPDR_query_results on Desktop

 * 09Aug2016(AM): Ethan went through AM's list of potential cases for all additional detailed data requests and compared against original Phase II "FCD, focal cortical dysplasia, dysplasia" path notes search list
  * confirmed no additional cases in different key word searches from original search
  * # path-confirmed cases- 2

 * 11Aug2016 (AM): RPDR query:
  * radiologically-confirmed FCDs during Phase II dates, since only 1 path confirmed (11/1/2013-8/1/2016)
   * radiology notes search for "focal cortical dysplasia, FCD, dysplasia" and selected brain MRI categories = 655 +/- 3

 * 15Aug2016 (AM): radiologically-confirmed Phase II cases' detailed data returned- 614 b/c excluding employees

 * 18Aug2016(AM) - the 4 numbers and letters appended to the Children's Hospital subject IDs are a key that Rudolph maintains at CHB to map the ID back to an MRN

 * 22Aug2016 (AM): EB identified 35 control cases (epilepsy but not FCD) for Phase II from MGH- 13 are possible FCD cases and 10 were ruled out cases (ie. where path note explicitly rules out FCD as diagnosis).

 * 22Aug2016(AM)- EB checked Phase I pathology notes containing the terms "focal cortical dysplasia, FCD or dysplasia" to see if  new RPDR search method (directly querying notes/reports) gave similar results to original Phase I results
  * new  method turned up more cases, 33 (original method had 31 according to wiki), but probably because 33 includes 11 "maybe" cases (5 of which are cancer)
  * outcome- can probably trust new search method (i.e. directly querying the notes files)

----
== Dataset Labeling ==
Create manual labels to indicate the location and extent of the lesion in the subjects with FCD, and indicate the radiological diagnostic criteria she/he used for each subject (e.g. cortical thickening, dysplastic mantle, signal  abnormalities, and/or sulcal asymmetry).

General info on labeling is found in a section in FcdWorkflow.

=== Status Notes - Phase I ===
 * 6Feb2014(NS) - the 14 selected subjects have been recon'd and fcd processed.  SS will be reviewing and labeling them (w/o fcd-detection knowledge).

 * 26Feb2014(NS) - laptop loaded with 13 MGH subjects delivered to EY to evaluate freeview and label FCDs.

 * 10Mar2014(NS) - EY finished MGH labeling and freeview eval.  reports found on google drive, Engineering/FCD_P2_Project, EdYang*.doc/.xls

 * 27Mar2014(NS) - SS finished labeling, put here: {{{/space/spike/1/users/sms/fcd}}}  for subjects FCD_002_D, FCD_007_C, FCD_009_B, FCD_010_B, FCD_013_B, FCD_014_B, FCD_015_C - Two right frontal fcd's. Marked as fcd_1.label and fcd_2.label, FCD_016_A, FCD_017_A - There is a cystic lesion in the hippocampus, but no cortical lesions.  Proabably not a great case for your method, FCD_012 - negative; all these labels copied to label dirs in {{{/autofs/cluster/p41/fcd_cmet/subjects}}} and renamed to fcd_ss.label to distinguish from EY labels).

 * Mar2014(NS) - EY finished labeling 15 CHB FCD subjects and RP transferred them to MGH ({{{/autofs/cluster/p41/fcd_cmet/}}}{{{CHB_subjs}}}).  SS labeled 12 subjects.  NS collected 23 non-FCD controls.  All subjects recon'd ({{{/autofs/cluster/p41/fcd_cmet/subjects}}}).  'Hit rate' report found on CorticoMetrics google drive in Engineering/FCD_P1_Project/FCD_P1_results.gsheet.  Phase II grant proposal contains summary description of evaluation (in google docs Grants/FCD_CAD_STTR_PHASE_II).

 * 29Apr2014(NS) - EY finished labeling 8 MGH FCD subjects: FCD_002_D, FCD_003_B, FCD_005_A, FCD_009_B, FCD_010_B, FCD_014_B, FCD_015_C, FCD_016_A, where for each subject these label files where created: axmask.mgz, cormask.mgz, sagmask.mgz, mask_adds.mgz, mask_muls.mgz.  mask_adds is ax/cor/sag added together, _muls is multiplied. mask_muls.mgz gives the best label.  files found in mri dir of each subject, and fcd_mask.mgz was created from mask_muls.mgz via the script mask_to_label.csh (mri_vol2vol and mri_cor2label) and from fcd_mask.mgz the file label/fcd_ey.label is created (_ey to distinguish from SS labels). EY's labels intersect with SS's label except for FCD_014, where EY's label was very close to SS (but EY's did not intersect the freesurfer fcd label).

=== Status Notes - Phase II ===
 * 8Feb2016 (NS) - task for AM: create surface labels from volume labels that were created for the phase I fcd data:
  * data is here: {{{/autofs/cluster/p41/fcd_cmet/subjects}}}
  * the volume-based labels of fcds found by steve stufflebeam (SS) and ed yang (EY) are listed in the file: {{{scripts/validfcdvollabels}}}
  * for each of the subjects in that file
   * first load fcd data in freeview:  {{{freeview -fcd $PWD subjid}}}
   * then load the label file (as an roi)
   * make note of the hemisphere of that fcd
   * create automatically-created surface labels by running:

{{{
mri_label2label \
  --s FCD_015_C \
  --srclabel fcd_2_ss.label \
  --trglabel lh.fcd_2_ss.p5p.label
  --hemi lh
  --paint 5 pial
  --trgsurf pial
}}}
 * replacing subjid and label names appropriately. note 'lh' appears twice.  also note the '3' param to --paint, which specifies to look for pial within no more than 3mm from a voxel label.  you may want to experiment with 1mm, so as to avoid any problems with jumping to a different gyri/sulci.
 * load the inflated surface, then load the newly created label (ex. lh.fcd_2_ss_p3p.label) and then using your best judgment, manually draw a single label around the fcd, and save it (with a name like lh.fcd_2_ss.man.label)
 * rinse, repeat for each subject.

 * 15July2016(AM)- NS discovered the CHB labels were incorrect. NS assumed that EY drew the fcd labels on the T1, so he had registered the mask volumes, containing the manually drawn labels, to T1s, whereas they were actually drawn on the FLAIR image. That meant all Childrens data labels were misaligned.  This mistake was mostly hidden by the fact that the patients remained relatively motionless in the scanner, so that the FLAIR and T1 were fairly closely aligned.  But this was not the case for subject FCD_210_1c13, where there is large movement between the FLAIR and T1.
  * So new labels for CHB need to be generated from the raw label data (mask volume).  The labels just need to be transformed using the existing FLAIR to T1 transform.  This needs to be run for all the FCD_2## series subjects (the ones from CHB)

{{{
mri_vol2vol --mov orig/fcd_mask_raw.mgz --targ FLAIR.mgz --lta transforms/FLAIRraw.lta --o fcd_mask_flair.mgz --interp nearest
}}}
 * then the new fcd_mask_flair.mgz vol should be viewed over the T1 and FLAIR (in mri dir), and compared against fcd_mask.mgz (the existing one) to confirm that its better aligned or at least as good as fcd_mask.mgz.  Then

{{{
mv fcd_mask_flair.mgz fcd_mask.mgz
}}}
 * Next the volume label files need to be regenerated:

{{{
mri_vol2label --i fcd_mask.mgz --id 1 --l ../label/fcd_ey.label
}}}
 * and then load fcd_ey.label and confirm it matches fcd_mask.mgz.

 * Then map the vol label to a surface label per the notes in the Phase II dataset labeling section below (ensuring that the proper hemi is identified and specified in the command).

 * Aug2016(AM)- EB reregistered the Children’s Hospital labels (200’s subject ID#s) drawn in the volume by neuroradiologists to the FLAIR scans
  * no FLAIR file for 204 or 207, so those labels were not remapped- still wrong

 * Aug2016(AM)- EB regenerated CHB surface labels for correctly registered labels (registered to FLAIR)

 * 12Aug2016(EB) - EB finished manually cleaning up all 23 FCD subjects' surface labels (reregistered CHB labels and original MGH labels) by redrawing labels on surface in tksurfer to follow main continuous geometric shape, getting rid of random areas not connected to main label (result of mapping label from volume to surface)
  * final label volume to use= ?h.fcd_ey.p3p.man.label or ?h.fcd_ss.p3p.man.label

 * 13Sept2016(NS) - NS demo'd freeview to John Conklin.  Suggestions for interface: have a preset number of FCDs identified.  Have one button to cycle through the pre-computed ROIs, and another button to turn its display on and off (clicking checkboxes to do this currently is too distracting).  Suggested providing DICOMs with ROIs included in the volume, for side-by-side comparison with non-ROI DICOM (this is an alternative to supplying a DICOM with just the ROIs and counting on the existing interface to overlay them).

 * 2Nov2016(AM) - RP copied over 6 new labeled Childrens' cases (FCD_3@@_xxx) to the CHB_data directory.

 * 12Dec2016 (AM) - BF, SS, NS and AM met to discuss labels needed to be improved for algorithm to work. SS said his initial labels were quickly done to indicate the slices and general area where the FCD was. AM to fix them, and ask SS if needs help.

 * 31Jan2017 (AM) - AM started fixing the labels. BF only cares about surface labels, so ?h.fcd_??.p3p.man are ones to edit.

 * 29May2017 (NS) - documentation and reorganization of label provenance:
  * created "Label History" section (below)
  * moved all 'original' labels (those provided directly by SS and EY) to <subj_id>/label/fcd_manual/<ss|ey>_orig
  * deleted EY's computed masked (created by either 'adding' or 'multiplying' the cor, ax, and sagmask.mgz files together, ie. {{{mris_calc -o add_mask.mgz cormask.mgz add axmask.mgz;mris_calc -o add_mask.mgz add_mask.mgz add sagmask.mgz}}} after confirming that the mris_calc usage shown produces files that match the add_mask.mgz and mul_mask.mgz files that EY provided.

 * 01Jun2017 (AM) - AM converted Ed's original labels (.nii volumes in the CHB_data directory) for new 3??'s Children's cases into cor, ax and sagmask.mgz files.

{{{
mri_convert FCD_Trace{Ax,Sag,Cor}.nii {ax,sag,cor}mask.mgz
}}}
 . The .mgz files were copied to the subjects directory (.../subjects/$subjid/label/fcd_manual/ey_orig/).

 * 14Jun2017 (AM) - AM renamed files and reorganized per BF preferences. renamed fcd_ey.label file ey.FCD.volume.label. deleted surface labels using p 5 parameter (p5p files) because previously determined p3p was better. renaming p3p label file names to indicate they are surface labels. BF only wants one label per case- choose which one is best- ey or ss.

=== Subject Table - Label History ===
 * the original labels created by SS, are found here:

{{{
find . | grep fcd_manual | grep ss_orig | grep "_ss\.label" | sort -n
}}}
 * SS labels were drawn in 'freesurfer'-space (eg. T1/T2/FLAIR data resampled to mri/orig.mgz) and were created as .label (ROI) files, so no post-processing was required, and so symlinks were created from {{{label/fcd_manual/ss_orig}}} to {{{label/fcd_manual}}}

 * the original labels created by EY are found here:

{{{
find . | grep fcd_manual | grep ey_orig | grep "cormask\.mgz\|axmask\.mgz\|sagmask\.mgz" | sort -n
}}}
 * EY labels seem to be drawn on a mix of T1 and FLAIR, so an assessment was conducted by loading <ax|cor|sag>mask.mgz and mri/orig/<001|FLAIRraw>.mgz and visually determining where the mask appeared to be drawn based on alignment with gm.

{{{
freeview -v 00?.mgz FLAIRraw.mgz ../../label/fcd_manual/ey_orig/*mask.mgz:colormap=heat:opacity=0.4
}}}
||'''Subject''' ||'''00? and FLAIRraw alignment''' ||'''label base?''' ||
||FCD_002_D ||very poorly aligned ||001 ||
||FCD_003_B ||very closely aligned ||either ||
||FCD_005_A ||001 + FLAIRraw off by few mm ||either ||
||FCD_009_B ||perfectly aligned ||either ||
||FCD_010_B ||no FLAIRraw || ||
||FCD_014_B ||off by several mm in z-dir ||001 ||
||FCD_015_C ||perfectly aligned ||either ||
||FCD_016_A ||no FLAIRraw || ||
||FCD_200 ||close, off by a couple mm ||seems to be FLAIRraw ||
||FCD_201 ||perfectly aligned ||either ||
||FCD_202 ||off by a few mm ||seems to be FLAIRraw ||
||FCD_203 ||close, off by a few mm ||either (probably FLAIRraw) ||
||FCD_204 ||no FLAIRraw || ||
||FCD_205 ||close, off by a few mm ||seems to be FLAIRraw ||
||FCD_206 ||off by a few mm ||either ||
||FCD_207 ||diff. probably only b/c diff. contrast ||probably FLAIRraw ||
||FCD_208 ||off by 1-2 mm ||either ||
||FCD_209 ||off by a few mm ||FLAIRraw ||
||FCD_210 ||poorly aligned ||FLAIRraw ||
||FCD_211 ||very close ||probably FLAIRraw ||
||FCD_212 ||off by ~4 mm ||FLAIRraw ||
||FCD_213 ||off by a few mm ||FLAIRraw ||
||FCD_214 ||very closely aligned ||probably FLAIRraw ||
||FCD_300 ||NOT DONE YET ||FLAIRraw ||
||FCD_301 ||NOT DONE YET- slightly off ||FLAIRraw ||
||FCD_302 ||NOT DONE YET||FLAIRraw ||
||FCD_303 ||NOT DONE YET- very close||FLAIRraw ||
||FCD_304 ||NOT DONE YET- very close||FLAIRraw ||
||FCD_305 ||NOT DONE YET- very close||FLAIRraw ||
||FCD_306 ||NOT DONE YET- FLAIR few mm up||FLAIRraw ||
||FCD_307 ||NOT DONE YET- FLAIR few mm up||FLAIRraw ||
||FCD_308 ||NOT DONE YET- way off||FLAIRraw ||
||FCD_309 ||NOT DONE YET- very close||FLAIRraw ||
||FCD_310 ||NOT DONE YET- very close||FLAIRraw ||
||FCD_311 ||NOT DONE YET- way off||FLAIRraw ||
||FCD_312 ||NOT DONE YET- slightly off||FLAIRraw ||
||FCD_313 ||NOT DONE YET- slightly off||FLAIRraw ||
||FCD_314 ||NOT DONE YET- large tilt down||mprage ||


----
== Dataset Analysis ==
Recon-all the dataset, and produce labels of cortical thickening anomalies for display in Freeview.

The general workflow is described here: FcdWorkflow

=== Status Notes - Phase II ===
 * RW added set-cursor-to-centroid of (fcd) label mod to freeview to support jumping to detected regions (labels).
 * Jan2014 - RW added -fcd flag which loads expected thickness files and FCD ROIs.
 * 13Apr2017(AM) - AM ran 6 new labeled CHB cases (300-305) through v6.0 recon-all. used -FLAIRpial flag.
 * 27Apr2017(AM) - AM ran rest of Boston cases (all MGH and 2?? Children's) through v6.0 recon-all. used -FLAIRpial flag for subjs w. flair data. see run_recon-all.csh.
 * May2017 (AM) - AM ran new Children's cases (3?? ones) through v6 recon-all.

=== Subject Table - Hit/Miss Assessment (Thickness only) ===
||'''Subject''' ||label (ROI) filename ||Thickness threshold min ||Hit? ||# hot spots (false positives)||
||FCD_002_D || || ||no || ||
||FCD_003_B || ||2 ||yes ||8 ||
||FCD_005_A || ||2 ||yes- not brightest spot ||10 ||
||FCD_009_B || ||2 ||yes || 5||
||FCD_010_B || ||2 ||YES ||6 ||
||FCD_014_B ||lh.FCD.surface.label ||rh.4.14,lh-2.18 ||Sort of- label below hot spot ||10 ||
||FCD_015_C ||lh.FCD.surface.label ||2 ||not really. ||12 ||
||FCD_016_A || || ||YES ||4 ||
||FCD_200 || ||2 ||not really. red, not yellow ||10 ||
||FCD_201 || || ||YES ||8 ||
||FCD_202 ||*NEEDS GENTLE || || || ||
||FCD_203 ||2 || ||NOT REALLY. RED, NOT YELLOW ||8 ||
||FCD_204 || || ||not really. red, not yellow ||13 ||
||FCD_205 || ||2 ||not really. red, not yellow ||8 ||
||FCD_206 ||*NEEDS GENTLE || || || ||
||FCD_207 || ||0.5 ||YES ||7 ||
||FCD_208 || || || yes|| 5||
||FCD_209 || || ||no ||18 ||
||FCD_210 || ||2 ||yes ||8 ||
||FCD_211 || ||2 ||yes ||12 ||
||FCD_212 || ||2 ||yes || 10||
||FCD_213 || || ||yes || 11||
||FCD_214 || ||2 ||no ||10 ||
||FCD_300 || || || || ||
||FCD_301 || || || || ||
||FCD_302 || || || || ||
||FCD_303 || || || || ||
||FCD_304 || || || || ||
||FCD_305 || || || || ||
||FCD_306 || || || || ||
||FCD_307 || || || || ||
||FCD_308 || || || || ||
||FCD_309 || || || || ||
||FCD_310 || || || || ||
||FCD_311 || || || || ||
||FCD_312 || || || || ||
||FCD_313 || || || || ||
||FCD_314 || || || || ||
12/21 hits

----
== Deliverables ==
{{{
/autofs/cluster/p41/fcd_cmet/
}}}
within the subjects/scripts/ dir is a spreadsheet called subjects_fcd.xls  which has info on scan type, data source, diagnosis, etc.

=== Status Notes - Phase I ===
 * 7Apr2014(NS) - 54 subjects total: 8 MGH, 13 CHB, 31 controls

=== Status Notes - Phase II ===
 * 7Nov2016(AM) - the previous cluster location of this data was- /autofs/cluster/p41/fcd_cmet. it was transferred to eris when the Martinos cluster died in Sept. 2016.

=== Other data ===
 * FCD data and IRB info we received in prior RO1 - FCD project from Bill Copen, not path-confirmed:

{{{
/autofs/cluster/con_005/users/copen
/autofs/space/rock_004/users/IRBs/FCD
}}}
 * FCD data from M.Ganz (see FcdNrudk)

{{{
/autofs/space/mercury_001/users/ganz/Data/EpilepsyCPH
}}}
----
== Demo / Example ==
{{{
cd /autofs/cluster/p41/fcd_cmet/
freeview -fcd $PWD fcd_demo
}}}
then load .label ROI files: fcd_1_ss, fcd_2_ss, fcd_ey, and use goto centroid function.
