#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

''Author(s): Doug Greve''

<<TableOfContents>>

'''See: [[Samseg]]'''

== Introduction ==
This page documents tests of SAMSEG atlases. The default SAMSEG atlas
was created by KVL using 20 subjects from the manually labeled 40 (aka
the Buckner40) using seg_edited8.mgz. This group consists of 5 young
healthy, 5, old healthy, 5 MCI, and 5 AD. DNG created a new atlas from
the same subjects using a different process and
seg_edited10.mgz. seg_edited10.mgz is important because it has a WM
strip between putamen and insula.

== Process to Create New Atlas ==
Samseg was run on the atlas subjects using the default atlas to generate extra-cerebral segmentation. The orig.mgz was
linearly registered 1mm MNI152 space using FSL FLIRT (as
executed in the FS mni152reg script). Resampled
seg_edited10+xcerebral.mgz to MNI152 1mm space. Changed the dimensions
from 182 x 218 x 182 to 181 x 217 x 181 (otherwise atlas building does
not work). There was one subject that had thalamus labeled as 9
instead of 10, so changed that. Ran kvlBuildAtlasMesh 4 6 7 6 1
(stiffness = 1) through one iteration to generate an initial
mesh. Then ran kvlBuildAtlasMesh 4 6 7 6 0.1 (stiffness = 0.1) through
30 iterations (10 days total). Created a custom version of makeAtlas.m
to create the final atlas using smoothingSigmaForLevel1=2 and
smoothingSigmaForAffine=2. The original makeAtlas.m had a
downsampling option that used different meshes for each level. I did
not understand it, so I used the same mesh for all levels and affine.
Atlases were created using different iterations of the mesh, eg,
CurrentMeshCollectionN.gz where N goes from 0 to 30.

== Accuracy and Computational Resource Evaluation ==

Samseg was run on each of the 18 subjects not used in the atlas for each of the 30 atlas iterations as well as the default atlas. The results below show that the new atlas is just as accurate as the default atlas in terms of dice scores and that the accuracy did not change much with atlas iteration. Interestingly, when samseg ran with the new atlas, it ran much faster and used less memory than when running with the default. When samseg was run with atlases with more iterations the execution times were faster and less memory was used.

=== Dice scores: new atlas vs default atlas ===

{{attachment:dice.default-vs-new30.gif||height="300"}}
<<BR>>'''fig 1:''' mean dice scores for all ROIs averaged over 18 subjects for the Default and New atlas iterated 30 times. * indicates a significant paired difference (p<.05) between the atlases. The differences are pretty small. It is expected that Putamen will be better in New30 because of the use of seg_edited10 in computing the dice.<<BR>> 

=== Samseg Execution Time when using new atlas vs default atlas ===

{{attachment:samseg.exectime-by-subject.default-vs-new30.gif||height="300"}}
<<BR>>'''fig 2:''' Execution time for each subject using a single-thread. New30 is the new atlas after 30 iterations. The when samseg uses the new atlas, it runs much faster (as much as 3x); Subject 5 was finished in 10 min. It is not clear why using the new atlas make samseg run so much faster .<<BR>> 

=== Samseg Memory Usage when using new atlas vs default atlas ===

{{attachment:samseg.memory-by-subject.default-vs-new30.gif||height="300"}}
<<BR>>'''fig 3:''' Memory usage for each subject using a single-thread. The when samseg uses the new atlas, it has a much smaller memory footprint. It is not clear why using the new atlas make samseg use less memory .<<BR>> 

=== Effect of iterating the atlas ===

{{attachment:dice.new05-vs-new30.gif||height="300"}}
<<BR>>'''fig 4:''' This plot compares samseg dice performance when the atlas was iterated 5 times vs 30 times. There is virtually no difference .<<BR>> 

{{attachment:dice-vs-atlas-iteration.hippo.gif||height="300"}}
<<BR>>'''fig 5:''' This plot shows how the dice for left hippo changes with atlas iteration for each subject. It does not appear that more atlas iterations cause the accuracy to get any better or worse.<<BR>> 

{{attachment:samseg.exectime-vs-iteration.gif||height="300"}}
<<BR>>'''fig 6:''' This plot shows how the samseg execution time changes with atlas iteration for each subject. There is a fairly substantial drop in execution time as the number of iterations changes from 3 to around 6.<<BR>> 

{{attachment:samseg.memory-vs-iteration.gif||height="300"}}
<<BR>>'''fig 7:''' This plot shows how the samseg memory usage changes with atlas iteration for each subject. There is a fairly substantial drop in memory usage as the number of iterations changes from 3 to around 6.<<BR>> 

== Effect on ability to detect age effects ==

The Aging40 data set (also aka the buckner40, but different than the manual data set) where analyzed with the new30 and default to test for an interaction with age effects. The age-vs-volume p-values were nearly identical for both atlases. There were no ROIs except brainstem to have a significant interaction with age (not clear why brainstem). Interestingly, the actually volume of some structures was significantly different between the two atlases. Eg, pallidum was 18% bigger in the new atlas; this was due to a fixed increase of about 253mm3 and a scaling of about 1.04 (see Figure 8). It appears that the new atlas is over-labeling pallidum (see Fig 8). This has been noticed in some other cases. Interestingly, the dice scores show that New30 is more accurate than Default for pallidum.

{{attachment:aging40.default-vs-new30.pallidum.gif||height="300"}}
{{attachment:aging40.004.pallidum.default-vs-new30.gif||height="300"}}
<<BR>>'''fig 8:''' Pallidum segmentations for default and new30 atlases (subject 004). The New30 tends to overlabel pallidum (ie, it labels some of the WM between pallidum and thalamus as pallidum).<<BR>> 
