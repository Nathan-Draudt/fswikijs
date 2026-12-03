#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Aseg Test | Siemens13 | Aseg to Manual Seg Comparison =

V6 was run on the Siemens13 dataset, and the overlap between the resulting aseg and the manual segmentation was computed.

== results ==

All subjects:<<BR>> 
 {{{mean = 0.84}}}<<BR>> 
 {{{overall = 0.88}}}

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all Siemens13 subjects<<BR>> 

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all Siemens13 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/Siemens13_FS60_aseg}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/Siemens13_FS60_aseg/analysis}}} 

'''GE14 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/Siemens13}}}
