#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Aseg Test | March 6 2017 =

Andrew ran samseg on the ADNI60 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its aseg.mgz.

== results ==

The mean overlap of the majority of subjects was above 0.8, but 19 subjects had a mean below 0.2

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all ADNI60 subjects<<BR>> 

The low dice scores seen in each failed subject were caused by inaccurate registration:

{{attachment:0341_regerror.png||height="300"}}{{attachment:0123_regerror.png||height="300"}}{{attachment:0934_regerror.png||height="300"}}
<<BR>>'''fig 2:''' subjects 0341, 0123, and 0934 with failed segSubSpace registration <<BR>> 

With the failed outliers removed, the mean dice coefficients for each label appear better than those in the previous buckner40 test (SamsegEvaluationMarch2016)

{{attachment:labels_dice.no_outliers.png||height="500"}}
<<BR>>'''fig 3:''' mean dice scores for each label over all non-outlier ADNI60 subjects<<BR>> 

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-06_ADNI60}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-06_ADNI60/analysis}}} 

'''adni test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/ADNI60}}}
