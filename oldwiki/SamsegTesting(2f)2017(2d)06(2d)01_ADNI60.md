#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Test | June 1 2017 | ADNI60 =

This is a test of Koen's modified affine registration on the ADNI60 test set. mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its aseg.mgz.

== results ==

This modified initialization completely fixed the [[SamsegTesting/2017-03-06_ADNI60|previous]] registration issue, and outperformed the dice of the [[SamsegTesting/2017-05-26_ADNI60|elastix affine registration]], which had about 5 somewhat-unsuccessful subjects, by roughly 0.025.

All subjects dice:

    mean: 0.845<<BR>>
    overall: 0.88 

{{attachment:subjs_dice.png||height="500"}}
<<BR>>'''fig 1:''' mean dice scores for all ADNI60 subjects<<BR>> 

Here are the mean dice coefficients for each label:

{{attachment:labels_dice.png||height="500"}}
<<BR>>'''fig 2:''' mean dice scores for each label over all ADNI60 subjects<<BR>>

== data location ==

'''main test directory:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-06-01_ADNI60}}}

'''charts and snapshots:''' {{{/autofs/cluster/fsm/users/samseg/tests/2017-06-01_ADNI60/analysis}}} 

'''ADNI60 test set data:''' {{{/autofs/cluster/fsm/users/samseg/subjects/ADNI60}}}
