#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test | June 1 2017 | Buckner39 =

This is a test of Koen's modified affine registration on the Buckner39 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its seg_edited.mgz.

== results ==

This modified initialization completely fixed the [[SamsegTesting/2017-03-19_Buckner39|previous]] registration issue, and slightly outperformed the [[SamsegTesting/2017-05-26_Buckner39|elastix affine registration]].

All subjects dice:

    mean: 0.83<<BR>>
    overall: 0.86

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Buckner39 subjects<<BR>> 

Here are the mean dice coefficients for each label.

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all Buckner39 subjects<<BR>>

== v6 aseg comparison ==

The difference between the samseg segmentation overlap and the aseg overlap was calculated to compare the performance of two against the manual segmentation. The mean aseg dice score across all Buckner39 subjects (0.85) is 0.02 greater than that of segSubSpace (0.83).

{{attachment:subjs_dice_compare_Buckner39_FS60_aseg.png||height="500"}}
<<BR>>'''fig 3:''' difference between mean dice results of the segSubSpace.mgz and aseg.mgz (green indicates greater samseg overlap)<<BR>> 

Samseg does significantly worse at labeling the cortex and the 3rd ventricle.

{{attachment:labels_dice_compare_Buckner39_FS60_aseg.png||height="500"}}
<<BR>>'''fig 4:''' difference between mean dice scores of the segSubSpace.mgz and aseg.mgz labels (green indicates greater samseg overlap)<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-06-01_Buckner39}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-06-01_Buckner39/analysis}}} 

'''Buckner39 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Buckner39}}}

'''Buckner39 v6 aseg data:''' {{{/autofs/cluster/fsm/users/samseg/tests/Buckner39_FS60_aseg}}}
