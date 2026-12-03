#acl BirnGroup:read,write,delete,revert All:

= Manual Segmentations for Aseg Atlas =
The directory I was working on is here:
{{{
/autofs/space/dijon_032/users/salat/RBnew
}}}

An old CMA directory with seg_edited3 is here:
{{{
/autofs/space/neo_003/recon/cma_seg_subs/CMA_edit
}}}

== June 2007 ==

We noticed a difference between the segmentations of seg_edited3 and seg_edited6.  It should have been that with each new version a new change was made, but a change to seg_edited3 is not included in seg_edited6.  We were unable to get ny guidance from the CMA - so I began to compare the differences.

Brad Dickerson has said that the hippocampus labels and the choroid labels of seg_edited3 are much better than seg_edited6.  These edits reflect months of work done by Brad and Seann Tulloch in the CMA in 2005.  I calculated a difference map between seg_edited3 and seg_edited6:

avwmaths seg_edited3.img -sub seg_edited6.img seg_editedDIFF.img
avwmaths seg_editedDIFF.img -abs seg_editedDIFF-abs.img
avwmaths seg_editedDIFF-abs.img -bin seg_editedDIFF-abs-bin.img
cp seg_edited3.mat seg_editedDIFF-abs-bin.mat

The resulting map showed that the other major difference was in the labeling of certain vessels.  In seg_edited6 these major vessels are labeled as None, but in seg_edited3 they are labeled as cortex.  I used a matlab script to find voxels labeled none in 6 and cortex in 3 and change them to none in 3, resulting in a seg_edited3-6 that has the good hippo labels and the good vessel labels.  I found the following systematic differences that should be easily fixed by a matlab script:

||seg_edited3||seg_edited6||matlab fix||
||*vessels labeled cortex||*vessels labeled none||*paste none labels into 3||
||*wm labeled as none||*wm labeled as wm||*paste wm labels into 3||
||*wm labeled as gm||*wm labaled as wm||*paste wm labels into 3||
||*ventricle labeled as none||*vent. labeled as vent.||*paste vent. labels into 3||
||*left cortex labeled as right||*left cortex labeled as left||*paste left labels into 3||
||*right cortex labeled as left||*right cortex labeled as right||*paste right labels into 3||
||*cortex labeled as none|| *cortex labeled as cortex||*paste cortex labels into 3||


I've also seen an inconsistent labeling of WM-hypointensities.  For these labels we want the non-laterlaized labels (WM-hypointensities and non-WM-hypointensities) as opposed to the ones that distinguish a hemi.  

To fix all the above issues I've created the following set of logical statements:<<BR>>
If - - - - -  in seg_edited3 and - - - - - in seg_edited6 then make it be - - - - - in seg_edited3:

1. Left-Cerebral-Cortex (3); None (0); None (0)<<BR>>
2. Right-Cerebral-Cortex (42); None (0); None (0)<<BR>>
3. None (0); Left-Cerebral-White-Matter (2); Left-Cerebral-White-Matter (2)<<BR>>
4. None (0); Right-Cerebral-White-Matter (41); Right-Cerebral-White-Matter (41)<<BR>>
5. Left-Cerebral-Cortex (3); Left-Cerebral-White-Matter (2); Left-Cerebral-White-Matter (2)<<BR>>
6. Right-Cerebral-Cortex (42); Right-Cerebral-White-Matter (41); Right-Cerebral-White-Matter (41)<<BR>>
7. None (0); Left-Lateral-Ventricle (4); Left-Lateral-Ventricle (4)<<BR>>
8. None (0); Right-Lateral-Ventricle (43); Right-Lateral-Ventricle (43)<<BR>>
9. Left-Cerebral-Cortex (3); Right-Cerebral-Cortex (42); Right-Cerebral-Cortex (42)<<BR>>
10. Right-Cerebral-Cortex (42); Left-Cerebral-Cortex (3); Left-Cerebral-Cortex (3)<<BR>>
11. Left-WM-hypointensities (78); n/a; WM-hypointensities (77)<<BR>>
12. Right-WM-hypointensities (79); n/a; WM-hypointensities (77)<<BR>>
13. n/a; Left-WM-hypointensities (78); WM-hypointensities (77)<<BR>>
14. n/a; Right-WM-hypointensities (79); WM-hypointensities (77)<<BR>>
15. Left-non-WM-hypointensities (81); n/a; non-WM-hypointensities (80)<<BR>>
16. Right-non-WM-hypointensities (82); n/a; non-WM-hypointensities (80)<<BR>>
17. n/a; Left-non-WM-hypointensities (81); non-WM-hypointensities (80)<<BR>>
18. n/a; Right-non-WM-hypointensities (82); non-WM-hypointensities (80)<<BR>>
19. None (0); Left-Cerebral-Cortex (3); Left-Cerebral-Cortex (3)<<BR>>
20. None (0); Right-Cerebral-Cortex (42); Right-Cerebral-Cortex (42)<<BR>>


The matlab script that did this is:<<BR>>
~jpacheco/matlab/merge6-and-3.m <<BR>>
and it created <<BR>>
'''mri/seg_edited3+6.mgz'''<<BR>>


There was anow a difference between the gray boundary above the corpus callosum.  This was an edit that had been made (shown in '''seg_edited7-noCC.mgz''').  I used the script ~jpacheco/matlab/replace_cc.m to remove the gray matter above the corpus callosum, creating '''seg_edited3+6-noCC.mgz'''.

The last step was to correct the WM-hypointensity labels.  They were first un-lateralized (i.e., changed from Left-WM-hypointensity and Right-WM-hypointensity to simply WM-hypointensity).  David Salat used some combinatsions of thresholding and labeling to generate volumes that had the WMSAs labeled, and I pasted these into the segmentation, generating '''seg_edited3+6-noCC-hypo-dil.mgz'''  These were all checked visually, and minor hand edits were made as needed.

The final copy of the segmentation was then copied to '''seg_edited8.mgz''' for each subject.

The last and final issue is that there are only 39 subjects in the atlas group now.  There was a slight discrepency in the list of subjects that had a seg_edited6 (42 of them) and a seg_edited3 (40 of them) - only 39 overlapped.  Upon further investigation of the 40 seg_edited3's that I was able to find, 2 of them are in fact the same subject (991025_vc1379 and vc1379).  The final list of subjects to use (39 total) are:<<BR>>
990205_vc783/ 990217_vc809/ 990317_vc876/ 990525_vc1024/ 990326_vc891/ 981102_vc604/ 981112_vc623/ 981204_vc660/ 981216_vc681/ 990104_vc700/ 990111_vc716/ 990114_vc722/ 990114_vc723/ 990119_vc740/ 990121_vc747/ 990128_vc764/ 990210_vc792/ 990211_vc799/ 990215_vc803/ 990405_vc922/ 990715_vc1131/ 990729_vc1168/ 990730_vc1172/ 990902_vc1249/ 990903_vc1253/ 990921_vc1289/ 991006_vc1337/ 991025_vc1379/ 991102_vc1401/ 991109_vc1420/ 991109_vc1423/ 991110_vc1425/ 991113_vc1439/ 991113_vc1440/ 991120_vc1456/ 991122_vc1463/ 991122_vc1465/ 991122_vc1479/ vc763/
