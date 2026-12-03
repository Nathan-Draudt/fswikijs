## page was renamed from LouisVinke/FHS
#acl FHSGroup:read,write,delete,revert

''This page is readable only by those in the fswiki/FHSGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Historical-FHS-Documentation.aspx
----
<<BR>>
<<BR>>

<<TableOfContents>>

= Project Summary =

Extension of the Framingham Heart Study (FHS) to identify risk factors for Alzheimer's disease and other types of dementia.  
Investigating both normal and abnormal brain aging patients who have been scanned on multiple visits throughout 
the later part of their life (7th - 11th decade of life).  The LCN is responsible primarily for editing
invivo recons (1.5T scanner) while weeding out cases which have excessive motion or poor contrast resulting in a
severely distorted aseg or surfaces.  Analyses include examining volumetric change between the 1st and 2nd scans
in cortical thickness and ROIs, particularly in the medial temporal lobe (possibly others as well).

According to the FHS grant proposal they specify 2365 subjects to be
enrolled in the study.  Of the original cohort
population there are 619 dementia-free survivors.  So the remaining 1746
would be subjects from the other cohorts, probably from the Offspring
cohort. 

'''This section may need more updates with current directions of the project'''

= Paths to Recons =
'''The FHS cluster space could use some further organization for simplification. This is the current state as of 2/9/2017.''' <<BR>>
There are 3 sets of data given to us by the FHS group. 
 * The first group, timepoint 1 (tp1), was mostly data acquired on 1 T scanners. This data was inspected by Ben and Louis, and it wasn't worth it to try to make edits to recons.  These subjects have an "_A" in their IDs.  Lists of these subjects and paths to data are here:
{{{
Subject lists:
1.  /autofs/cluster/fhs/docs/tp1_1pt5T_subjects_part1.txt
2.  /autofs/cluster/fhs/docs/tp1_1pt5T_subjects_part2.txt
3.  /autofs/cluster/fhs/docs/tp1_1pt5T_all_subjects.txt
4.  /autofs/cluster/fhs/docs/tp1_1T_subjects.txt
5.  /autofs/cluster/fhs/docs/tp1_all_subjects.txt 

Corresponding paths to data:
1. /autofs/cluster/fhs/recons_CS1/1.5T
2. /autofs/cluster/fhs/recons_1.5_A
4. /autofs/cluster/fhs/recons_CS1/1T

Corresponding data tables:
1. /autofs/cluster/fhs/tables/FHS-tp1-recons_CS1_1.5T-subjects*.csv
2. /autofs/cluster/fhs/tables/FHS-tp1-recons_1.5_A-subjects*.csv
4. /autofs/cluster/fhs/tables/FHS-tp1-recons_CS1_1T-subjects*.csv
}}}

 * The second group, timepoint 2 (tp2), was acquired on 1.5 T scanners. It is also referred to as 1.5 T first timepoint. These subjects were processed with QATools to find values so that the worse subjects were excluded. Subjects with low WM SNR and high WM intensity variance were found to need a lot of edits, so were excluded (~25-30% of subjects excluded; the exact numbers for these values are still being looked into, Louis thinks that it was subjects that were both 1 standard deviation below mean WM SNR and 1 standard deviation above WM intensity variance were excluded).  A subset of subjects that passed automatic QA testing were edited.  These subjects have a "_B" in their IDs.
{{{
FHS inventory spreadsheet (from Louis):
/autofs/cluster/fhs/FHS_inventory.xls

Subject lists:
1.  /autofs/cluster/fhs/docs/tp2_qa-passed_edited_subjects.txt
2.  /autofs/cluster/fhs/docs/tp2_qa-passed_all_subjects.txt
3.  /autofs/cluster/fhs/docs/tp2_qa-failed_subjects.txt
4.  /autofs/cluster/fhs/docs/tp2_qa-passed_excluded_subjects.txt
5.  /autofs/cluster/fhs/docs/tp2_all_subjects.txt

Corresponding paths to data:
1. /autofs/cluster/fhs/recons/edits
2. /autofs/cluster/fhs/recons_tp2_unedited  
        # NOTE: this is a symlink to /autofs/cluster/extempo/fhs/recons
3. /autofs/cluster/fhs/recons

Corresponding data tables:
1. /autofs/cluster/fhs/tables/FHS-tp2-edited-subjects*.csv
2. /autofs/cluster/fhs/tables/FHS-tp2-unedited-subjects*.csv
3. /autofs/cluster/fhs/tables/FHS-tp2-unedited-failed-qa-subjects*.csv
}}}

 * The third group, timepoint 3 (tp3) was acquired on 1.5 T scanners.  These were processed, but no automatic QA was done on them.  We were unfunded at the time of receiving these subjects, so just ran them through recon-all. These subjects have a "_C" in their IDs.
{{{
Subject list:
/autofs/cluster/fhs/docs/tp3_all_subjects.txt

Path to data:
/autofs/cluster/fhs/recons_tp3

Corresponding data table:
/autofs/cluster/fhs/tables/FHS-tp3-unedited-subjects*.csv
}}}





= Recons =

All recons and fhs data processing should be done with the frozen version of freesurfer that can be found here:
/autofs/cluster/fhs/FS_5_1_frozen/stable5_1_0/

source /autofs/cluster/fhs/FS_5_1_frozen/stable5_1_0/SetUpFreeSurfer.csh

There is a small bug in that version of freeview so it is best to use the dev version for visualization.

----

As of 7/9/13 we have finished editing all the recons in: 
/autofs/cluster/fhs/recons/FHS100_edits

Many of the cases had very thin cortex, Bruce advised re-running these cases with the following command line (for both hemis):
mris_make_surfaces  -max_gray 100 -min_gray_at_white_border 80 -min_border_white 95 -max_csf 30 -max_border_white 100 -min_gray_at_csf_border
30 -max_gray_at_csf_border 70 -whiteonly $s lh

The relevant spreadsheet can be found here (ask Lee or Allison if you need gmail access):

google-docs: [[https://docs.google.com/spreadsheet/ccc?key=0AktKxb5fbfLhdEVTbkRnMWZHYUZ4TktGRExkdjFSb0E&usp=drive_web#gid=0|link]]

cluster back-up: /autofs/cluster/fhs/docs/FHS100_edits_07-29-2014.xlsx

----

We briefly begun editing 152 FHS recons with neuropath data, but project priorities were changed shortly after.

google-docs: [[https://docs.google.com/spreadsheet/ccc?key=0AktKxb5fbfLhdEZkckhTaWNzSXphV2xBdk1xMEVsUkE&usp=drive_web#gid=0|link]]

cluster back-up: /autofs/cluster/fhs/docs/FHS_neuropath_07_29_2014.xlsx

----

First timepoint 1.5T cross-sectional data

google-docs: [[https://docs.google.com/spreadsheet/ccc?key=0AktKxb5fbfLhdEVaNHVSbzhuZlJSTnNoalF2cmlydnc&usp=drive_web#gid=0|link]]

cluster back-up: /autofs/cluster/fhs/docs/FHS_edits_googledoc_backup_10-16-2014.xlsx

----
First timepoint 1.5T cross-sectional data: T2 and PD scans

Many of the cross-sectional subjects at this timepoint have T2 and PD scans in addition to T1 scans.  These were converted by Louis, and are located in the {{{<subject>/mri}}} directories.

A summary list of subjects with these scans can be found here:
{{{
/autofs/cluster/fhs/docs/T2_PD_subjs.txt
}}}

Some of these subjects have two runs of T2 and PD scans, as well as FLAIR.  More details on this information can be found here:
{{{
/autofs/cluster/fhs/Incoming_FHS_cases/T2-PD-GRE-FLAIR_ALL/subjects_table.xls
}}}


= Editing Tips =
== Using T2 to Enhance Skull Stripping ==

Many of the cases have poor contrast near the skull/gm boundary. This can lead to failure of the skull stripping step and surfaces which are too inaccurate to manually edit quickly. If you have tried adjusting the watershed threshold and it was ineffective, you can use a T2 scan (if the subject has one) to help get a more accurate skull strip. Look in the mri directory for a file called '''T2.anat.mgz'''. If it is there you can run the steps outlined below. 

'''Note: These steps must be run before any other editing happens!'''

{{{
mri_convert T2.anat.mgz T2.anat.nii.gz
}}}
This converts the .mgz file to a compressed nifti.

{{{
bet T2.anat.nii.gz T2.anat.bet.nii.gz
}}}
Bet is an FSL tool that performs a more aggressive skull stripping. 

{{{
mri_convert -rl brainmask.mgz T2.anat.bet.nii.gz T2.anat.bet.mgz
}}}
This converts the .nii.gz file into a bet.mgz. The -rl flag tells mri_convert to re-slice the T2 in the same way brainmask.mgz is sliced. 

{{{
mri_mask brainmask.mgz T2.anat.bet.mgz brainmask.bet.mgz
}}}
This step uses the T2 as a mask over brainmask.mgz and any voxels outside of the mask are removed. The "fixed" volume is named brainmask.bet.mgz. 

{{{
cp brainmask.bet.mgz brainmask.mgz
}}}

This overwrites the original brainmask so your changes will take effect in the next recon-all. Remember, these steps must be done before any other editing happens. 
After you have corrected the skull strip, you should re-run the subject through the recon-all pipeline to regenerate more accurate surfaces. Then you can begin your manual edits.

----

= FHS Contact Info =
'''Sudha Seshadri ''' (FHS PI): suseshad [at] bu [dot] edu

'''Rhoda Au''' (FHS Supervisor): rhodaau [at] bu [dot] edu

'''Ben Wasserman''' (FHS RA): bwasserm [at] bu [dot] edu

     FTP transfer setup, consent form updates, specific questions about datasets, unofficial liason to FHS group.

'''Maureen Dunn''' (FHS RA): mbdunn [at] bu [dot] edu

    deidentifies FHS dicoms

'''John Kean''' (FHS IT): johnkean [at] bu [dot] edu

     FTP transfers

'''Alisse Singer ''' asinger [at] bu [dot] edu
     RA working with Rhoda

= Meeting Summaries =

---- 09/13/11 (Mert, Jorge, Louis) ----
Louis showed us his tools that will hopefully eventually help with automatic
quality control (q/c).
We also looked at the webpage (on the wiki) created by Nick for his quick and dirty
q/c. This basically involves using qdec to look at scatter plots (of for example
hippocampus volume) and visually inspecting for "outliers".
We decided that we should integrate this into Louis' toolbox.

I will be emailing Rhoda to see if we can speed up the copying over of the FHS
data. Currently we have ~300 cases copied over and recon'd. There about 1700 more
(These are only timepoint 2 scans from the FHS). There were a small number (~16) of
GE scans that have been excluded. Louis and/or Jorge were going to ask the FHS guys
about these -- also Louis is going to ask about variation in other scanner
parameters - (TE?). 

Our goal is to have all the data copied over and recon'd by the end of October (?)
One small project we just came up with is "the automatic detection of recon
failures". For this, Louis agreed to invent a grading matrix (quality grade times
failure type -- e.g. 3 grades by 2 (aseg/surface)). I wonder if it would be useful
to survey people in the lab to get some input on this?
Once we have decided on a grading system (e.g. in a week or so), Louis can start
going through some (100?) FHS recons and grade them.
Our goal is to train a "classifier" (e.g. Support Vector Machine, neural network,
etc.) to predict the grade of a recon based on the aseg/aparc summary stats (plus
SNR and any other measure we can compile and think may be useful).
So, maybe Louis it would be a good idea to have a script that basically compiles
all these numbers into one big csv file with headers denoting what the
corresponding measure is.

= Notes =

1. As of 9/09/11 39 cases have a TE of 2.96 which differs from the majority TE of 3.93.  It seems to be affliated with only one scanner (Avanto 25152), but not all (126) cases scanned on that scanner have a TE of 2.96. Bandwidth may have been decreased, causing reduced TE for some scans.  Column C in FHS_Inventory.xls contains the TE values for each case.

= History =
In 2007, Allison Stevens edited ~60 subjects as part of a pilot study to test the feasibility of editing FHS recons. Surfaces were poor so the goal was to use gm & wm estimates from the aseg, however would have only excluded 7 cases for poor surfaces in the end. There were 12 cases that had either underlabeled or overlabeled putamen. Also received 11 cases with longitudinal data to run. These were run with an old longitudinal stream that is no longer deemed good. These data were all located in /autofs/space/sake_014/users/FHS.

In 2009, Carole Palumbo started visiting the lab to learn how to edit FHS recons on another set of 60 subjects, again for a pilot grant to test feasibility. This data is here: /autofs/space/sake_014/users/FHS.We continued to work on optimizing fs stream to get better results with FHS data. We were able to get much more accurate surfaces by this point, however, the data still required many hours of manual editing. 
On July 29, 2009, Sudha emailed Bruce to ask him to write the scope of
work for the grant and asked if it would including "reading 2 scans per
person for about 1500 persons". Bruce agreed.

5/13/2010 - Bruce and Allison met with Carole, Rhoda, Sudha and Phil at BU
to discuss the scope of work for the renewed dementia grant. At this
meeting, Sudha said we were to analyze all 6,000+ scans for all
timepoints (1, 2, and 3) despite the original statement of work.

7/6/2010 - Bruce emailed Sudha, Rhoda, and Phil to say he checked the
scope of work and verified that we only agreed to check 1500 x 2 scans.
Bruce said we could do more but that would require hiring an additional
person. Sudha said she checked as well as saw we were correct about the
3,000 scans. Sudha also said they did not yet have the NOGA.

9/12/2010 - Sudha emailed us to check that we had an IRB and to notify us
that the funding for the first year was funded for only 10 of the 12
months. She said the subcontract funds would be set up for this smaller
amount.

9/28/10 - Bruce emailed Sudha to say we would have to redo the budget and 
statement of work to reflect the 20% cut in budget of the subcontract. He
said he would have to reduce the number of scans we are committed to
processsing although we will still try to do as many as we can.  He said we will aim to get all the reasonable 
quality ones done. Bruce agreed that we could commit to volumetric analysis for all of the 1500 that have good enough quality scans. This lead to the new scope of work:
"For the proposed project, we will analyze the MRI neurological imaging data that are of sufficient quality from 1500 individuals enrolled in the Framingham Heart Study. The majority of the subjects will have two scans acquired years apart that will be analyzed using explicitly longitudinal analysis algorithms to generate regional volume estimates. In addition, we will consult on the group-level statistics and hypothesis testing once the processing of the individual scans has been completed.

10/29/2010 - Bruce emailed Sudha to ask about how setting up the
subcontract funds was going. We were interviewing RA candidates at this   
time to hire someone to take on the FHS workload. Bruce also emailed Rhoda
to figure out what would be the best way to transfer FHS data to us.

Sept 2010 - April 2011 - worked with FHS to get data transferred however the FHS IRB required the data be de-identified before it was stored at MGH. Worked with FHS to find best way to de-identify data within their current computer setup. At this time FHS was setting up a way to FTP the data to us. 

5/11/2011 - FHS begun the transfer of its first 50 subjects to us. 

6/29/2011 - by this time we had 150 subjects transferred to us since they could only be sent in batches of 50. 

9/13/11 Decided to see if there was a way to speed up copying over of FHS data. At this point, we had about 300 cases copied over and processed. All of these scans were only from timepoint 2. 
Sept 2011 - Discovered discrepancy in some of the data. 39 cases have a TE of 2.96 which differs from the majority TE of 3.93. Also identified 16 scans from GE scanners that had to be excluded as it is not advisable to compare subjects scanned on different scanner platforms. This information along with the info as well as info on other scans that could not be processed due to missing dicoms was emailed to FHS on 9/27/11.
There were more budget cuts at this time but I do not know by how much. 
11/4/2011 - 650 cases were ready to be transferred to us from FHS for a total of 1,230 cases. By this time, we had used the cases we had received so far to come up with a rating scale by which to assess their quality given the range of quality in the data. Louis was also working on a series of scripts to make viewing so much data faster.

Late Nov 2011 - October 2012 - Ben was hired to expedite the FHS data transfers, processing, and editing. Taught Ben how to run data through freesurfer and how to edit recons. Helped Ben process and check 1T and 1.5T data with freesurfer using our clusters. Allison, Louis, and Ben looked through the scans to assess quality. We also received more GE scans and ended up looking into how the GE scans could be processed as the dicom formats were very old and could not be processed by our tools. 

*Ben's focus on this specific FHS dataset ended around May 2012 after which he began to pick up several other FHS projects. 

12/12/2011 - met with Sudha, Rhoda, Mert, Jorge, Bruce, Louis, & Allison at MGH. Jorge presented the work he had done to create longitudinal analysis tools for the data. At the meeting, it was decided that we would check 100 processed subjects and characterize their quality in order to better estimate the time it would take to edit them in the future. These results were to be ready by January. Sudha planned to go through the list of regions fs labels and choose which were of most interest to FHS. 

1/27/2012 - teleconference call with Sudha, Rhoda, Alexa, Phil (?), Bruce, and Louis. Louis presented his results on the 100 cases checked for quality. From this meeting, it was decided Louis was to send Alexa a list of all the cases we had so far and Alexa would choose 100 from that list for us to edit. The goal was to compare the cases before and after editing, get an idea of how many cases might need to be excluded, & to better estimate how much time was needed to do the edits. 

*Bruce said we were now unfunded and this would have to be put on hold however Ben could proceed with the edits. Bruce, Allison, and Louis continued to help Ben assess the quality of the FHS scans during this unfunded period. 

My understanding is that the dementia grant funding was extended another year and so the MGH subcontract was to not be paid in 2012 but rather during that extended year.

3/29/2012 - Rhoda asked if we could assess the quality of the 1T scans and give estimates on how long it would take to edit them. We proceeded to process the 1T scans (about 200 cases). Quality of 1T scans was deemed too poor to proceed with them. 

6/13/2012 - Met with Sudha, Rhoda, Phil, Bruce, Doug, Alexa and Allison to discuss progress. Did not have many cases edited at this point since we became unfunded by the time we were ready to begin with editing. Time prior to this date had been spent getting data transferred, processed, checked for overall quality, and preparing results on subsets of data we were asked to check for quality (see dates above). 

During this meeting, it was agreed to give Doug information on subjects with stroke (he requested this in April 2012) in order for him to look at white matter abnormalities.

Sudha requested we not edit but instead process all 3000 scans and send her the stats on those unedited. Bruce warned that this would not give reliable measures. Agreed to process all 1.5T scans received so far by December and to discard scans that were not usable, however, Bruce said this data would likely not be of publishable quality. 

Agreed to quality check 100 scans chosen by Alexa that would best represent the FHS population and compare the edited versions to non edited versions. The first goal was to quickly check these subjects for outliers and assess the general quality of the data. Alexa sent us the 100 cases sometime between this meeting and September as well as a list of regions FHS wanted to focus on. The 100 were chosen from a larger set of 1035 that we deemed acceptable based on preliminary quality assessments.

9/14/2012 - Bruce had a teleconference with FHS in which it was decided we would make 60 of the FHS cases our top priority to investigate whether MR contrast has a signature of tangle distribution. Editing of other cases stopped and these 60 became our focus. 

9/24/2012 - Louis had so far made it through checking 20 of the 100 scans. Still waiting on receiving the list of IDs for the 60 high priority cases.

11/12/2012 - Rhoda and Bruce discuss over email how to proceed with the data analysis. The plan became to provide raw, first pass data in December as initially planned however it was not to be used for analysis. Alexa could at least use this data to familiarize herself with the measures to plan for analysis. Also, we were to present a timeline in December to get FHS analyzable data. Rhoda suggested we send the data in batches instead of all at once with FHS specifying which cases were highest priority. 

11/16/2012 - first pass assessment of the 100 cases was completed.

11/12/2012 - 71 neuropath cases were received and processed. Editing was delayed until we could learn from FHS the priorities in editing for the other FHS cases so that these cases could be done in the same fashion. We also requested information on how many of these 71 overlapped with the dementia cohort to make sure we were not editing the same scans twice. We did not receive this information until some time mid-2013, I believe.

12/3/2012 - presented time estimates to FHS:
No editing, assessment of all 1,589 cases x 2 time points: 615 hours
Editing 1160 cases (after automatic wm analysis suggests which to exclude) x 2 timepoints: 
2,204 hours or 552 days for editing only surfaces
464 hours, 116 days for editing only the volume segmentation (aka aseg)
2,668 hours or 668 days for editing both surfaces and aseg

1/12/2013 - sent FHS spreadsheet containing preliminary fs measures for 1,058 cases with the rest of the cases excluded for poor quality, problems with the dicoms, etc.. 

3/25/2013 - Sudha emailed us with the final list of regions of interest to focus our editing efforts on so that they will be the most reliable. Alexa said she was waiting for this information to be able to use the analysis we sent on 1/12/2013. We were waiting on this information in order to determine our editing strategy. Sudha asked us to work on editing the 100 cases so Alexa could check the kappa for the sample. Louis informed her that a good portion of those 100 were determined to be unusable and it was decided that Alexa would suggest new cases to replace the ones thrown out (44). 

5/24/2013 - received the 44 replacement cases from FHS

7/12/2013 - Editing of the 100 cases was complete
These cases had poor gm/wm contrast throughout the superior portion of the brain resulting in thin cortical surfaces. After assessing that edits could not fix this problem and the majority would have to be excluded for this reason, we reprocessed all of these subjects after optimizing the fs stream to improve on this problem.  This delayed us from getting the 100 cases done sooner.

7/17/2013 - Doug requested some demographic information in order to proceed with his analysis of the edited vs. non edited version of the ~100 cases (which as this point were 97 cases after others were excluded).

8/5/2013 - FHS sent Doug the ages of the subjects but not other demographics requested. At this time, we also began focusing on editing the neuropath subjects again. The understanding was that we would not be given the neuropath measures we were interested in until we turned in the edited subjects so editing would be biased by diagnosis. These measures of interest have never been given to us.

8/22/2013 - Doug sent Rhoda report of his results with recommendations on which structures not to include in analysis. Doug's report showed that freesurfer had improved the results we could get out of the 1T data. 

Rhoda emailed Phil and Sudha with the new priorities:
1. Edit those who have a scan now (2011-now) and have at least one scan from the first round of testing (1999-2005) and a second scan (2005-2011). 
2. Edit those who do not have a scan from the first round but have a scan from the second round.

August 2013 - Bruce informed me that the # of scans in the scope of work was reduced to 1,000 due to our budget being decreased by 40%. This is the new scope of work:
For the proposed project we will perform volumetric analysis on
      the MRI neurological imaging data that are of sufficient quality
      from 1000 individuals enrolled in the Framingham Heart Study.
      The majority of the subjects will have two scans acquired years
      apart that will be analyzed using explicitly longitudinal
      analysis algorithms to generate regional volume estimates. This
      includes assessing the quality of all 2,000 scans, and
      generating regional volume estimates for those that are of
      high-enough quality to produce accurate results. In addition, we
      will consult on the group-level statistics and hypothesis
      testing once the processing of the individual scans has been
      completed.



8/26/2013 - Doug and Louis have a teleconference with Sudha and Claudia (postdoc). Sudha said she felt the areas that would have to be excluded in an unedited dataset (as seen in Doug's report) were too extensive to completely use unedited data. Getting edited data by the end of November or December was Sudha's priority. 

8/30/2013 - Since the overlap of subjects between the 71 neuropath subjects of great interest to us and the dementia cohort was very small (only 5 cases), the neuropath study was put on hold so that we could deliver as many edited cases as possible from the dementia cohort to FHS.

Sept 2013 - Doug agreed to get 300 edited cases to Sudha and Claudia by the end of the year and another 200 for a total of 500 by March.

12/5/2013 - 259 cases had been edited. Since these were done by 3 different individuals to make it possible to deliver 300 cases in 4 months to FHS, Allison requested these cases be analyzed with a set of quality assurance scripts to ensure consistency. This analysis revealed some inconsistencies that needed to corrected across the 259 subjects. 

12/27/2013 - 294 cases were completed and passed on to Doug to run another quality analysis on them.

1/7/2014 - Doug sent FHS a zip file with 288 subjects. Some subjects were excluded from our final 294 due to Doug's QA analysis. 

Jan 2014 - Doug was investigating whether the additional edits done to remove parahippocampal and occipital dura (these were the inconsistencies highlighted by Louis after the QA analysis) made a difference. Doug was also creating some tools to help make editing easier/faster (the goal was to identify the most edited regions and display this as a surface map for each subject). 

Doug's results: He saw a 12% difference made by the cerebellum edits; 2% difference made by the entorhinal edits. 9% difference in calcarine sulcus & ?% in the over-the-temporal lobe pail edit. Doug can't say if the change is a good thing or bad thing. On 1/22/2014, the editors came up with a list of edits to focus on. 

1.) hippocampal/parahippocampal/entorhinal edits (MTL)
 2.) cerebellum edits  (lateral wings)
 3.) anterior temporal lobe control points  (sometimes also TPJ-ish areas)
 4.) pial edits above temporal lobe – check both sides
 5.) check calcarine
 
Before marking as finished (IP --> Y only after rerun launchpad job finished, some cases not entirely rerun after edits)
 -check hippo/amyg/cerebellum segmentations
 -scan through case one last time

Jan/Feb 2014 - we lost two of the three technicians working on the FHS project. We quickly sought to hire individuals to replace them. We were able to get two individuals part-time, one by late February and one by late March. They had prior experience editing freesurfer-processed data but needed to be trained on how to edit the FHS cases as they require much more detailed editing.



5/28/2014 - Doug updated Sudha on the status of editing and set a new deadline for getting her the remainder of the 500 cases: end of May.

5/30/2014 - Doug sent FHS a zip file with 501 subjects (288 were from the previous batch we finished and 213 were new).
6/1/2014 SOW updated:
For the proposed project we will perform volumetric analysis on the MRI neurological imaging data that are of sufficient quality from 800 individuals enrolled in the Framingham Heart Study. The majority of the subjects will have two scans acquired years apart that will be analyzed using explicitly longitudinal analysis algorithms to generate regional volume estimates. This includes assessing the quality of all 1,600 scans, and generating regional volume estimates for those that are of high-enough quality to produce accurate results. In addition, we will consult on the group-level statistics and hypothesis testing once the processing of the individual scans has been completed.

June 2014 - September 2014
Ronny, Khoa, and Louis continued to work on editing some FHS cases yielding another ~100 edited. Allison M, Lee, and Ani trained in how to edit FHS. 

2014
Lee, Doug, Allison, and Bruce met to discuss how to proceed with FHS especially how to handle the longitudinal data. Bruce said Sudha sent him an email saying the budget would be cut but gave no further info. Sudha also told Bruce to focus on the cross-sectional cases.

February 2015 ?
Stopped editing FHS cases until we could hear on the budget cuts

March 4, 2015
Met with Rhoda to discuss how to proceed given the looming budget cuts. 
 
October 19, 2015
Met with Rhoda. Discussed a July grant deadline, and looking at other measures (genetics, voice recordings, wearables) that can be correlated with neuropsych/neuroimaging data.

July 5, 2016
Met with Rhoda and two people from her group who want to do machine learning analysis on this data. Want to look for signs of pre-MCI, and whether asymptomatic data can predict who/when symptoms occur. They have funding for 4th round of imaging (1st is 1T, 2nd and 3rd is 1.5T, 4th is 3T), 1300-1400 subjects in all 3 groups. Also want to use Emily's WMSA tools for this data. They have 11 years of digital pen/voice recording data that they want to integrate into analysis.  They want stats files for subjects to do preliminary analysis (all subjects, even unedited).

December 14, 2016
Internal meeting. Decide we want to process data longitudinally. Emily ran WMSA tool on their data and looked good. Ideally they should make an atlas of manual labels to use for this.

January/February 2017
Lee met with Alisse to go over common FHS edits and plans for grant submission. During the meeting, it was suggested to run ~20 subjects at two different timepoints in ~4 groups (control, MCI, AD, high vascular risk, and potentially another group FHS was thinking about) through longitudinal FS 6.0, then apply Emily's WMSA tool. Alisse ended up sending us a list of 547 subjects from tp2 and tp3 to process by early to mid February for a March grant submission. As of 2/9/2017, subjects have been processed through longitudinal recon-all, and some subjects have been used for WMSA analysis (though launchpad is delaying this). 4 subjects have been excluded due to bad input images or no T2/FLAIR in at least one of the timepoints.


= Incoming Data Received =

/autofs/cluster/fhs/Incoming_FHS_cases

'''THIS SECTION NEEDS TO BE UPDATED'''

'''09-30-2011 [1-1803_B <-> 1-2382_B]:''' 144 cases - 1-1931_B (GE). 1-2106_B (GE). 1-2211_B (Missing DCMs). 1-2348_B (GE) excluded (1-1917_B, 1-1932_B potentially excluded).

'''09-19-2011 [1-1040_B <-> 1-1802_B]:''' 147 cases - 1-1377_B (GE). 1-1154_B (Acq Params), 1-1088_B (GE) excluded.

'''09-07-2011 [1-0656_B <-> 1-1035_B]:''' 93 cases - 1-0744_B (GE), 1-0745_B (GE), 1-0807_B (IMA), 1-0834_B (GE), 1-0836_B (GE), 1-0857_B (GE), 1-0983_B (GE) excluded.

'''09-01-2011 [1-0509_B <-> 1-0655_B]:''' 49 cases - 1-0520_B (GE) excluded.

'''06-22-2011 [1-0320_B <-> 1-0507_B]:''' 48 cases - 1-0447_B (GE), 1-0493_B (GE) excluded.

'''05-27-2011 [0153_B <-> 0318_B]:''' 47 cases - 0163_B (GE), 0270_B (GE), and 0271_B (GE) excluded.

'''05-11-2011 [0004_B <-> 0148_B]:''' 49 cases - 0130_B (GE) excluded.

--- Total: 577 cases ---

 * On 05/11/2016, incoming data (DICOMs) were backed up onto gigantor and deleted from the cluster space to make room for tp3 data. The data was transferred onto 2 separate gigantor disks for redundancy (both have the same data):
{{{
/mnt/FSARCHIVE006/users/fhs/Incoming_FHS_cases
/mnt/FSARCHIVE007/users/fhs/Incoming_FHS_cases
}}}

* 1076 timepoint 3 subjects were given to Doug on an external hard drive.  These were unorganized DICOMs, which were organized using a script sent by Ben Wasserman (OrganizeDicomDirs.py in the below directory).  The data is here:
{{{
/autofs/cluster/fhs/Incoming_FHS_cases/timepoint_3
}}} 


= Outgoing Data =
''' May need updates from time before 2015 '''

 * 1/7/2014 - Doug sent FHS a zip file with 288 subjects.
 * 5/30/2014 - Doug sent FHS a zip file with 501 subjects (288 were from the previous batch we finished and 213 were new).
 * 1/6/2016 - Claudia Satizabal Barrera and Sudha wanted the norm and aseg files from the edited and unedited tp2 subjects. These were sent by Lee using a the secure FTP server set up by John Kean from BU.  The files transferred (~3GB) and more info are here:
{{{
/autofs/cluster/fhs/transfer/transfer_20160106
}}}
 * 7/25/2016 - After meeting with Rhoda, they wanted stats files for all subjects we processed.  This transfer includes lists of all subjects, stats tables, and also a subset of ~50 random subjects (they wanted us to send a small group of subjects for them to run tests on). Notes and files sent are here:
{{{
/autofs/cluster/fhs/transfer/transfer_20160725
}}}

 * 1/4/2017 - Transferred all data (tp1 (1T mostly), tp2 edited and unedited, tp3, and the version of FS used to process it) onto a encrypted disk which was sent to FHS. Notes and what was transferred are listed in this directory:
{{{
/autofs/cluster/fhs/transfer/transfer_20170104
}}}

 * 2/10/2017 - (In progress, not sent yet) Data for grant submission. A set of 547 subjects from tp2 and tp3 were ran through the FS 6.0 longitudinal stream, and Emily ran the WMSA tool on these subjects.  Data for these subjects, as well as folder to put any additional information on the transfer are here:
{{{
/autofs/cluster/fhs/long
/autofs/cluster/fhs/transfer/transfer_20170210
}}}
