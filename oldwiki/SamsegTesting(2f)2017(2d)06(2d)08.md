#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Test | June 8 2017 =

This is a continuation of testing Koen's affine registration, and this page documents results using the Siemens13, GE14, Buckner40, and ADNI-HIPPO test sets. Previous kvlreg test results using ADNI60 and Buckner39 are located at [[SamsegTesting/2017-06-01_Buckner39]] and [[SamsegTesting/2017-06-01_ADNI60]].

== Siemens13 ==
'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-08_Siemens13

These results are compared to the previous Siemens13 test: [[SamsegTesting/2017-03-25_Siemens13|2017-03-25_Siemens13]] <<BR>>
mean dice: '''0.8318''' (0.0007 ''increase'') <<BR>>
overall dice: '''0.8692''' (0.0005 ''increase'')

{{attachment:siemens13.png}}

== GE14 ==
'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-08_GE14

These results are compared to the previous GE14 test: 2017-05-23_GE14 <<BR>>
mean dice: '''0.7679''' (0.0009 ''decrease'') <<BR>>
overall dice: '''0.8330''' (-0.0015 ''decrease'')

{{attachment:GE14.png}}

== Buckner40 ==
'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-08_Buckner40

These results are compared to the previous Buckner40 test: [[SamsegTesting/2017-03-25_Buckner40|2017-03-25_Buckner40]] <<BR>>
mean dice: '''0.8529''' (-0.0005 ''decrease'') <<BR>>
overall dice: '''0.882''' (-0.0025 ''decrease'')

{{attachment:buckner40.png}}

The poor score of subject 128 is due to a faulty registration that extrudes the frontal lope into the eye socket:

{{attachment:eyeintrusion_128.png||height=300}}


== ADNI HIPPO ==
'''results:''' /autofs/cluster/fsm/users/samseg/tests/2017-06-08_ADNIHIPPO

These results are compared to the previous ADNIHIPPO test: [[SamsegTesting/2017-04-14_ADNIHIPPO|2017-04-14_ADNIHIPPO]] <<BR>>
mean dice: '''0.9543''' (-0.0011 ''decrease'')

{{attachment:adnihippo.png}}

The four subjects with no score can be ignored (issue with original labels). The poor score of subject 002_S_0954_108600 is due to faulty registration which also results in the incorrect labeling of the brainstem as cerebellum:

{{attachment:brainstem_adnihippo.png||height=300}}
