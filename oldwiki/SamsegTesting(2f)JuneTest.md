#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Robust Samseg Test - June 2017 =

== Results Summary ==

{{attachment:resultstable.png}}

[[https://docs.google.com/spreadsheets/d/1eyWr9GD4I82WEir1rrrrD3xbxFH4VjtwNvqabha_HbE/edit#gid=0|working gsheet]]

'''8-THREADED TEST'''

Run on 14 ADNI60 subjects:<<BR>>
'''avg:''' 14.8 min (890 s)<<BR>>
'''best:''' 13.0 min (782 s)

'''NOTES'''<<BR>>
 * Any subject with a dice < 0.60 qualifies as a failure
 * ADNI-HIPPO results are excluded from the total average
 * The lower average GE dice seems mostly due to poor aseg labeling - some GE subjects had an extremely bright right hemi bias (1014, 1015), and samseg actually did a better job at segmenting
 * This test uses fs version defined by the Jun 22 commit: '''5de490f24f782024c9c1e581674b942fabbf5999'''
 * Jobs were run on oribi. It took about 6 days to run ~2000 subjects
 * '''path:''' /autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017

<<BR>>

'''Comparing Samseg to fs-aseg dice:'''
||samseg vs. fs aseg	||subject test set	||mean DICE diff	||test date||
||Manual Labels	||Buckner39	||-0.02	||03-25-2017||
||	||Siemens13	||-0.008	||03-25-2017||
||	||GE14	||-0.003	||03-25-2017||
||	||ADNI - HIPPO	||0.018	||04-18-2017||
||      ||OASIS-TRT||-0.02||07-12-2017||

== Failures ==

'''subject:''' Buckner40 - 128 <<BR>>
'''issue:''' registered frontal lobe over eye socket region<<BR>>
'''path:''' /autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/Buckner40/128/segSubSpace.mgz

{{attachment:buckner40_128.png||height=225}}

'''other subjects with this issue:'''<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_1150_3T/388031/segSubSpace.mgz<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_1150_3T/119525/segSubSpace.mgz<<BR>>

----

'''subject:''' ADNI_1150_3T - 120411 <<BR>>
'''issue:''' poor registration<<BR>>
'''path:''' /autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_1150_3T/120411/segSubSpace.mgz

{{attachment:ADNI1150_120411.png||height=225}}

'''other subjects with this issue:'''<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_714_1.5T/39519/segSubSpace.mgz<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_714_1.5T/51533/segSubSpace.mgz<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_714_1.5T/68581/segSubSpace.mgz<<BR>>
/autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_714_1.5T/143520/segSubSpace.mgz<<BR>>

----

'''subject:''' ADNI_714_1.5T - 149771<<BR>>
'''issue:''' poor cortical labeling - gm labeled as wm, and gm extends into dura <<BR>>
'''path:''' /autofs/cluster/fsm/users/samseg/tests/RobustTestJune2017/ADNI_714_1.5T/149771/segSubSpace.mgz

{{attachment:ADNI714_149771.png||height=225}}
