#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Aseg Test | Buckner40 | March 25 2017 =

Samseg was run on the GE14 test set after modifying the registration step so that Rician noise is added to the input image. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its aseg.mgz.

== results ==

Adding noise fixed the poor registration that occurred for subjects 144, 145, 149 in the [[SamsegAsegTesting/2017-03-17_Buckner40|previous test]], and it also seemed to improve the mean dice score slightly for some subjects, like 108 and 141.

All subjects:<<BR>> 
 {{{mean = 0.86}}}<<BR>> 
 {{{overall = 0.89}}}

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Buckner40 subjects<<BR>> 

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all Buckner40 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Buckner40}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Buckner40/analysis}}} 

'''Buckner40 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Buckner40}}}
