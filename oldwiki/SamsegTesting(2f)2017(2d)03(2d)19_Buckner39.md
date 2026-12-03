#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Test | March 19 2017 =

Andrew ran samseg on the Buckner39 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its seg_edited.mgz.

== results ==

The mean overlap of 18 subjects was above 0.8, but 21 subjects had a mean of ~0.05

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Buckner39 subjects<<BR>> 

Every unsuccessful subject's low dice was due to inaccurate registration. Specifically, each segSubSpace volume is placed too high relative to the brain:

{{attachment:981102_vc604_regerror.png||height="300"}}
<<BR>>'''fig 2:''' subject 981102_vc604 with poor segSubSpace registration<<BR>>

Here are the mean dice coefficients for each label with the 21 outliers removed

{{attachment:labels_dice.no_outliers.png||height="500"}}
<<BR>>'''fig 3:''' mean dice scores for each label over all non-outlier Buckner39 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_Buckner39}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_Buckner39/analysis}}} 

'''Buckner39 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Buckner39}}}
