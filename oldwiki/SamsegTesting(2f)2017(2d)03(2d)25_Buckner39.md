#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Aseg Test | Buckner39 | March 25 2017 =

Samseg was run on the Buckner39 test set after modifying the registration step so that Rician noise is added to the input image. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its seg_edited.mgz.

successful subjects:
 {{{mean = 0.83}}}<<BR>>
 {{{overall = 0.86}}}

== results ==

Adding noise had no effect on the poor registration that occurred for 21 subjects in the [[SamsegAsegTesting/2017-03-19_Buckner39|previous test]] (plots in link).

== v6 aseg comparison ==

The Buckner39 data set was also run through v6, and the overlap between a subject's aseg and seg_edited was computed ([[SamsegAsegTesting/Buckner39_V60_aseg|Buckner39_V60_aseg]]). The difference between the samseg segmentation overlap and the aseg overlap was calculated to compare the performance of two.

When ignoring the 21 outliers with unsuccessful registration, the mean aseg dice score across successful Buckner39 subjects (0.85) is 0.02 greater than that of segSubSpace (0.83).

{{attachment:subjs_dice_compare_Buckner39_FS60_aseg.png||height="500"}}
<<BR>>'''fig 2:''' difference between mean dice results of the segSubSpace.mgz and aseg.mgz (green indicates greater samseg overlap)<<BR>> 

The following chart excludes the 21 outliers:

{{attachment:labels_dice_compare_Buckner39_FS60_aseg.no_outliers.png||height="500"}}
<<BR>>'''fig 2:''' difference between mean dice scores of the segSubSpace.mgz and aseg.mgz labels (no outliers) (green indicates greater samseg overlap)<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Buckner39}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Buckner39/analysis}}} 

'''Buckner39 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Buckner39}}}
