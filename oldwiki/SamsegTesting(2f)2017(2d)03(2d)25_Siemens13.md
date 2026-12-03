#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

= Samseg Test | Siemens13 | March 25 2017 =

Samseg was run on the Siemens13 test set after modifying the registration step so that Rician noise is added to the input image. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its manualseg.mgz.

== results ==

Dice scores are different than the those from the [[SamsegAsegTesting/2017-03-19_Siemens13|previous test]].

All subjects:<<BR>> 
 {{{mean = 0.83}}}<<BR>> 
 {{{overall = 0.87}}}

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Siemens13 subjects<<BR>> 

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all Siemens13 subjects<<BR>> 

== v6 aseg comparison ==

The Siemens13 data set was also run through v6, and the overlap between a subject's aseg and manualseg was computed ([[SamsegAsegTesting/Siemens13_V60_aseg|Siemens13_V60_aseg]]). The difference between the samseg segmentation overlap and the aseg overlap was calculated to compare the performance of two. The following plots visualize the segSubSpace overlap subtracted by the aseg overlap.

The difference between the mean aseg performance and segSubSpace performance for each subject is small. The mean aseg dice score across all Siemens13 subjects (0.84) is 0.008 greater than that of segSubSpace (0.83).

{{attachment:subjs_dice_compare_Siemens13_FS60_aseg.png||height="500"}}
<<BR>>'''fig 3:''' difference between mean dice results of the segSubSpace.mgz and aseg.mgz (green indicates greater samseg overlap)<<BR>> 

{{attachment:labels_dice_compare_Siemens13_FS60_aseg.png||height="500"}}
<<BR>>'''fig 4:''' difference between mean dice scores of the segSubSpace.mgz and aseg.mgz labels (green indicates greater samseg overlap)<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Siemens13}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Siemens13/analysis}}} 

'''Siemens13 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Siemens13}}}
