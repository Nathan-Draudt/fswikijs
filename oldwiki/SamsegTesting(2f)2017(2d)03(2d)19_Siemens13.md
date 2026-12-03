#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Test | March 19 2017 =

Andrew ran samseg on the Siemens13 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its manualseg.mgz.

== results ==

The mean overlap for each subject was above 0.8:

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Siemens13 subjects<<BR>> 

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all Siemens13 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_Siemens13}}}

'''charts:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_Siemens13/analysis}}} 

'''Siemens13 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Siemens13}}}
