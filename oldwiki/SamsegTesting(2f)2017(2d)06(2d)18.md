#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Test | June 18 2017 =

This documents a Buckner39 and ADNI60 test of Koen's 06/15 commit, which "enables multi-resolution processing and tunes the optimization process to something much more reasonable". Here are the results compared to the test on June 1st (both sets performed worse):

== ADNI60 ==

'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-18_ADNI60

These results are compared to the previous ADNI60 test: [[SamsegTesting/2017-06-01_ADNI60|2017-06-01_ADNI60]] <<BR>>
mean dice: '''0.8377''' (-0.0081 ''decrease'') <<BR>>
overall dice: '''0.8776''' (-0.0053 ''decrease'')

{{attachment:adni60.png}}

== Buckner39 ==


'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-18_Buckner39

These results are compared to the previous Buckner39 test: [[SamsegTesting/2017-06-01_Buckner39|2017-06-01_Buckner39]] <<BR>>
mean dice: '''0.8218''' (-0.0074 ''decrease'') <<BR>>
overall dice: '''0.8574''' (-0.0048 ''decrease'')

{{attachment:buckner39.png}}
