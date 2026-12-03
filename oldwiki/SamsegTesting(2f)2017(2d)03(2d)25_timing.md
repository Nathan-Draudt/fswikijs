#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>


= Samseg Timing Report | March 25 2017 =

samseg was run on 2 Buckner39 subjects (990205_vc783 and 990317_vc876) with 8 threads on both oribi and nike. fs_time was used to get samseg timing information, and mri_compute_seg_overlap was used to compare the subject's segSubSpace.mgz with its seg_edited.mgz. 

== results ==

The oribi runs, averaging at 20.9 minutes, were roughly 3 times faster than the nike runs.

=== 990205_vc783 ===

 '''-oribi-'''<<BR>>
 mean dice: {{{0.8332 +/- 0.0681}}}<<BR>>
 overall dice: {{{0.8625}}}<<BR>>
 fstime: {{{samseg N 7 e 1361.28 S 31.80 U 6347.76 P 468% M 6773304 F 741 R 6645610 W 0 c 21762 w 429534 I 569760 O 317952 L 0.45 0.37 0.29}}}<<BR>>
 elapsed time: '''{{{22.7 min}}}'''

 '''-nike-'''<<BR>>
 mean dice: {{{0.8332 +/- 0.0683}}}<<BR>>
 overall dice: {{{0.8625}}}<<BR>>
 fstime: {{{samseg N 7 e 4046.65 S 280.77 U 18020.11 P 452% M 6763352 F 122 R 76047874 W 0 c 453098 w 432349 I 161872 O 343280 L 36.57 36.09 35.82}}}<<BR>>
 elapsed time: '''{{{67.4 min}}}'''

=== 990317_vc876 ===

 '''-oribi-'''<<BR>>
 mean dice: {{{0.8570 +/- 0.0428}}}<<BR>>
 overall dice: {{{0.8885}}}<<BR>>
 fstime: {{{samseg N 7 e 1150.26 S 29.02 U 5385.31 P 470% M 5221172 F 1 R 6020453 W 0 c 12436 w 371785 I 0 O 301280 L 1.88 3.68 3.21}}}<<BR>>
 elapsed time: '''{{{19.2 min}}}'''

 '''-nike-'''<<BR>>
 mean dice: {{{0.8572 +/- 0.0434}}}<<BR>>
 overall dice: {{{0.8895}}}<<BR>>
 fstime: {{{samseg N 7 e 3362.62 S 260.95 U 14549.97 P 440% M 5212576 F 1 R 61294093 W 0 c 395764 w 383294 I 12600 O 321976 L 36.42 38.40 39.35}}}<<BR>>
 elapsed time: '''{{{56.0 min}}}'''

== Data ==

Timing info is stored as {{{timing.log}}} in the samseg outdir for each subject.

The oribi timing test dir: {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-27_Buckner39_8THREADS_oribi}}}<<BR>>
The nike timing test dir: {{{/autofs/cluster/fsm/users/samseg/tests/2017-03-25_Buckner39_8THREADS_nike}}}
