#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test | May 26 2017 | ADNI60 =

samseg (with newly added elastix) was run on the ADNI60 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its aseg.mgz.

== results ==

With the exception of a few subjects with scaling issues, the elastix initialization fixed the [[SamsegTesting/2017-03-06_ADNI60|previous]] registration issue.

All subjects dice:

    mean: 0.82<<BR>>
    overall: 0.87 

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all ADNI60 subjects<<BR>> 

Some subjects with dice scores less than 0.8 seem to be properly oriented but poorly scaled, with labels reaching outside of the actual brain regions. Here are screenshots of subjects 0031, 0257, and 0544. This issue is also noticeable in subjects 0042, 0057, 0341, 0535, 0698, and 0889, but to a lesser degree.

{{attachment:0031issue.png||height="300"}}{{attachment:0257issue.png||height="300"}}{{attachment:0544issue.png||height="300"}}<<BR>>
<<BR>>'''fig 2:''' subjects 0031, 0257, and 0544, with over-scaled segmentations that include parts of the skull and matter below the cerebellum<<BR>> 

Here are the mean dice coefficients for each label:

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 3:''' mean dice scores for each label over all ADNI60 subjects<<BR>> 

It's important to note that the mean dice scores of previously successful subjects actually dropped ~0.01 since the last test, but this is largely due to subjects such as 0257 and 0543, which have extended segmentations that include non-brain matter.

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-05-26_ADNI60}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-05-26_ADNI60/analysis}}} 

'''ADNI60 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/ADNI60}}}
