#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test | GE14 | March 25 2017 =

Samseg was run on the GE14 test set after modifying the registration step so that Rician noise is added to the input image. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its manualseg.mgz.

== results ==

Adding noise fixed the poor registration that occurred for subjects 1331 and 1333 in the [[SamsegAsegTesting/2017-03-19_GE14|previous test]].

All subjects:<<BR>> 
 {{{mean = 0.77}}}<<BR>> 
 {{{overall = 0.83}}}

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all GE14 subjects<<BR>> 

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all GE14 subjects<<BR>> 

== v6 aseg comparison ==

The GE14 data set was also run through v6, and the overlap between a subject's aseg and manualseg was computed ([[SamsegAsegTesting/GE14_V60_aseg|GE14_V60_aseg]]). The difference between the samseg segmentation overlap and the aseg overlap was calculated to compare the performance of two. The following plots visualize the segSubSpace overlap subtracted by the aseg overlap.

The difference between the mean aseg performance and segSubSpace performance for each subject is almost negligible. The mean aseg dice score across all GE14 subjects (0.77) is only 0.003 greater than that of segSubSpace (0.77).

{{attachment:subjs_dice_compare_GE14_FS60_aseg.png||height="500"}}
<<BR>>'''fig 3:''' difference between mean dice results of the segSubSpace.mgz and aseg.mgz (green indicates greater samseg overlap)<<BR>> 

The performance differences between the aseg and the segSubSpace are more apparent when looking at the individual label scores. The segSubSpace appears to do slightly worse at labeling almost all brain regions except the wm and accumbens (particularly the left):

{{attachment:labels_dice_compare_GE14_FS60_aseg.png||height="500"}}
<<BR>>'''fig 4:''' difference between mean dice scores of the segSubSpace.mgz and aseg.mgz labels (green indicates greater samseg overlap)<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_GE14}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_GE14/analysis}}} 

'''GE14 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/GE14}}}
