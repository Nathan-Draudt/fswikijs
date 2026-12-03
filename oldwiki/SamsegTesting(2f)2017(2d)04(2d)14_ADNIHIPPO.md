#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test | ADNI-HIPPO | April 14 2017 =

samseg was run on the ADNI-HIPPO test set (135 ADNI subjects with manual hippocampus labels). mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its associated hippo.mgz (L and R hippocampus labels).

== results ==

The mean hippocampus overlap (segSubSpace.mgz) across ADNI subjects is 0.96. This mean excludes the 4 cases with dice scores of 0.0, as these cases have inaccurately oriented manual labels.

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' hippocampus dice scores for all ADNI135 subjects<<BR>> 

=== V6.0 aseg comparison ===

The hippocampus overlap was also computed for the v6.0 aseg and compared with the associated segSubSpace.mgz score. On average, samseg outperforms the v6.0 aseg in hippocampus labeling by a dice difference of 0.018: 

{{attachment:subjs_dice_compare_ADNIHIPPO_FS60_aseg.png||height="500"}}
<<BR>>'''fig 2:''' difference between mean hippocampus dice scores of the segSubSpace.mgz and aseg.mgz (green indicates greater samseg overlap)<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-04-14_ADNIHIPPO}}}

'''charts:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-04-14_ADNIHIPPO/analysis}}} 

'''V6.0 aseg test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/ADNIHIPPO_FS60_aseg}}}

'''ADNI135 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/ADNI-HIPPO}}}
