#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Test - April 2018 =

''Full test of the python port''

Samseg was run on a total of 2460 subjects from the following test sets

 * buckner40
 * adni60
 * buckner39
 * ge14
 * siemens13
 * sasha22
 * adni30
 * bigvent30
 * oasis70
 * ixi79
 * miriad20
 * adni714 1.5T
 * adni1150 3T

== Results ==

=== Runtime ===

The average runtime was '''37.8 ± 13.5 mins''' with roughly 4% of subjects taking longer than an hour. This is about 35% faster than matlab.

{{attachment:runtime.png}}


=== Memory Usage ===

The average memory usage was '''5.8 ± 0.3 GB''', which is almost half the matlab memory consumption.

{{attachment:memory.png}}


=== Parallel ===

Buckner40 subjects were run with 1, 2, 4, 6, and 8 threads. The average 8-threaded runtime was 13.30 mins, and the best-case run took 8.81 mins (subject 131).

{{attachment:thread-runtime.png}}

=== Dice ===

The test is a repeat of the last matlab test, and the average dice score between the samseg output of python and matlab is 99.6%.

== Hard Failures ==

=== OASIS Alignment ===

There were 13 '''oasis70''' subjects that failed with the following matlab error:

{{{
Error using chol
Matrix must be positive definite.
Error in samsegment (line 562)
}}}

and corresponding python error:

{{{
numpy.linalg.linalg.LinAlgError: Singular matrix
}}}

Each of these subjects was slightly off-center, potentially due to the cropping of scans with an FOV greater than 256:

{{attachment:oasis-failures.png}}

This error can be replicated by running samseg with the following input:

{{{
/autofs/cluster/fsm/users/samseg/subjects/oasis70/raw/OAS1_0124_MR1/orig.mgz
}}}

=== ADNI 1.5T failure ===

This subject exited with the following alignment error:

{{{
RuntimeError: /autofs/cluster/fsm/users/samseg/freesurfer/innolitics/icv/GEMS2/kvlAtlasMeshDeformationOptimizer.cxx:327:
itk::ERROR: AtlasMeshDeformationLBFGSOptimizer(0x559750e60f60): search direction is not a descent direction!
}}}

There doesn't appear to be anything wrong with the input image, which is located here:

{{{
/autofs/cluster/fsm/users/samseg/subjects/adni714-1.5T/raw/67324/orig.mgz
}}}

The matlab log is here:

{{{
/autofs/cluster/fsm/users/samseg/tests/2018-04-python/adni714-1.5T/67324/samseg-matlab.log
}}}
