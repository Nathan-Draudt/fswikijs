#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test | June 5 2017 | elastix vs kvlreg =

This is a comparison of two initial registration methods, elastix and Koen's affine registration, using the ADNI60 and Buckner39 test sets.

------

== Dice Difference ==

These charts plot the difference in dice scores produced by the two registration methods, with a positive difference representing a greater kvlreg accuracy.

{{attachment:diffplot.png}}

------

== Overlap Between Elastix and Kvlreg ==

The overlap between the elastix segmentations and the kvlreg segmentations was calculated with mri_compute_seg_overlap. Here are the results:

=== ADNI60 ===

 mean: 0.92<<BR>>
 overall: 0.96

{{attachment:adni60_subjs_dice.png||height="500"}}
 <<BR>>'''fig 1:''' mean dice between elastix and kvlreg for all ADNI60 subjects<<BR>>

{{attachment:adni60_labels_dice.png||height="500"}}
 <<BR>>'''fig 2:''' mean dice between elastix and kvlreg for each label over all ADNI60 subjects<<BR>>

=== Buckner39 ===

 mean: 0.97<<BR>>
 overall: 0.98

{{attachment:buckner39_subjs_dice.png||height="500"}}<<BR>>
 '''fig 3:''' mean dice between elastix and kvlreg for all Buckner39 subjects<<BR>>

{{attachment:buckner39_labels_dice.png||height="500"}}<<BR>>
 '''fig 4:''' mean dice between elastix and kvlreg for each label over all Buckner39 subjects<<BR>>
