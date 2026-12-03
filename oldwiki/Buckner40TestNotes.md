## page was renamed from Buckner40Images
''see also:[[https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Testing|Buckner40Testing]] ,[[https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Notes|Buckner40Notes]], and [[https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Images|Buckner40Images]]   <<BR>>''

This page is an experiment for better documenting the FreeSurfer Testing of the Buckner40. Previous Versions (such as Buckner40Notes) have just listed text descriptions of each subject's problems. There was no tracking of changes to the code, bug fixes, or images to illustrate problem cases. Hopefully this can serve as a record for the v6.0 testing, as well as an image repository for problem areas. Details and cases are listed here, along with links to some screenshots of problem cases.

'''Index''' <<TableOfContents>>

= Version: Stable6-2014-04-28 =
'''FreeSurfer Location:''' /autofs/cluster/freesurfer/subjects/test/dev_versions/stable6-2015-04-28

'''Subjects:'''

 * '''v5.3:''' /autofs/space/birn_045/users/BWH/buckner_data/group_study_fs5.3.0_unedited/
 * '''v6.0:''' /autofs/space/birn_045/users/BWH/buckner_data/fs6.0_testing/stable6-2015-04-28

== General Information: ==
'''5/12/2015: '''

 * '''medial'''
  * large amounts of both positive and negative significance in cingulate area
  * entorhinal area thinner in dev
  * lingual area thicker in dev lateral
 * '''lateral'''
  * many areas show dev is thinner (small red blobs)
  * insula blue for both hemis, but rh has higher sig
  * lateral orbital frontal dev is thinner for lh, but no difference in rh
  * superiorfrontal in rh

[[https://surfer.nmr.mgh.harvard.edu/fswiki/Buckner40Images#Groupstatsdiffoutput.3A|Groupstatsdiff Pics]]

== Outlier Cases: ==
 * '''Cingulate: '''dev midline is shifted to the left of 5.3. Usually does a good job at catching the gyri on the midline, but sometimes gm gets excluded from the rh because of the shift
  * '''008, 106''', '''124''', '''129''', '''133'''
  * See Pics Here

 * '''Lingual: ''' Dev is more accurate in a lot of places. Hugs wm and is smoother. 5.3 is more wiggly
  * '''124, 130 '''
  * See Pics Here

 * '''Medial Orbital Frontal: '''This area looks pretty rough. 6.0 usually does not include enough gm and the pial surf hangs back where the 5.3 wm surf is.
  * '''008, 114, 106, 130'''
  * See Pics Here

 * '''Insula: '''on lateral edges (in coronal view) looks like 6.0 wm line smoother...is this better though? hard  to say because contrast is poor in this region. On inferior side of brain the surfaces get messed up because of the hippocampus...so insula thickness varies greatly.
  * '''008, 128'''
  * See Pics Here

 * '''Templobe/EC:''' missing gm and wm in a lot of cases. 6.0 aparc+aseg shows EC greatly reduced...lots of "unknown"
  * '''008, 106, 124, 130, 145'''
  * See Pics Here

 * '''Pericalcarine: '''6.0 looks okay, wm more conservative but this isn't a bad thing....
  * '''130'''
  * See Pics Here

 * '''Precuneus: '''6.0 wm line doesn't cut as far in as 5.3 in a few places. Should it?
  * '''106'''
