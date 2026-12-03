#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx

----
<<BR>>
<<BR>>

= Samseg Test | GE14 | March 19 2017 =

Andrew ran samseg on the GE14 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its manualseg.mgz.

== results ==

The mean overlap of most subjects was above 0.75, but 2 subjects had a mean of ~0.08

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all GE14 subjects<<BR>> 

Both unsuccessful subject's (1331 and 1333) low dice was due to inaccurate registration:

{{attachment:1331_regerror.png||height="300"}}{{attachment:1333_regerror.png||height="300"}}
<<BR>>'''fig 2:''' subjects 1331 and 1333 with poor segSubSpace registration<<BR>>

Here are the mean dice coefficients for each label with the 2 outliers removed:

{{attachment:labels_dice.no_outliers.png||height="500"}}
<<BR>>'''fig 3:''' mean dice scores for each label over all non-outlier GE14 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_GE14}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-19_GE14/analysis}}} 

'''GE14 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/GE14}}}
