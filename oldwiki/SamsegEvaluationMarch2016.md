#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

''Author: Lee Tirrell''

= Samseg Evaluation March 2016 =

'''See: [[Samseg]]'''

== Introduction ==

Data on timing and accuracy of Koen's aseg tool was needed for a grant submission.  Tests were ran using the default !FreeSurfer subject bert and the Buckner 40.

== Results ==
=== Timing ===
The effect of image resolution and number of computational threads on samseg computation time was first tested on a single subject, bert.  The orig.mgz was downsampled to 2mm and 3mm resolution, and samseg was ran on these as well as the original 1mm image with 1, 2, 4, 8 and 16 threads (5 repetitions each, see Figure 1).  There is a clear decrease in computation time with more threads, which levels off around 8-16 threads.  The 2mm and 3mm images have similar computation times, which are shorter than the 1mm images. <<BR>>
|||||||| Computation Time (minutes) ||
|| Threads || 1mm image || 2mm image || 3mm image ||
|| 8 || 19.5 || 13.7 || 13.6 ||
|| 16 ||  16.4 || 13.4 || 13.0 ||

{{attachment:threads-vs-time.png||height="750"}} <<BR>> 
'''Figure 1:''' Threads vs. time for samseg computation for input images of different resolutions <<BR>>

The samseg was also computed for the Buckner 40 dataset using 8 and 16 threads.  This took 27 minutes and 21.9 minutes per subject, respectively (Figure 2), much longer than the time bert took to compute. <<BR>>
{{attachment:buckner40_threads_v_time.png|| height="500}}<<BR>>

'''Figure 2:''' Runtime of samseg computation for the Buckner 40 dataset using 8 and 16 threads. <<BR>>

=== Accuracy ===
{{{mri_compute_overlap}}} was used to compute the Dice coefficient between the aseg and samseg. The samseg of bert has a mean Dice coefficient  of 0.82 and an overall dice coefficient of 0.85.  See Figure 3 for the coefficients of the different anatomical regions labeled in the aseg.  The downsampled 2mm and 3mm images have similar Dice values. <<BR>>

{{attachment:dice_bert_1mm_name.png||height="750"}} <<BR>>
'''Figure 3:''' Dice Coefficient of !FreeSurfer labels for bert <<BR>> 

For some of the Buckner 40 subjects, there is a clear problem in the samseg.  Figure 4 shows the mean overlaps for these subjects, with 3 subjects having near 0 overlap, 4 subjects having ~25% overlap, and 2 subjects having ~50% overlap. <<BR>> 

{{attachment:mean_overlap_buckner40.png||height="750"}} <<BR>>
'''Figure 4:''' Mean overlap for the Buckner 40 subjects <<BR>> 
Upon inspecting one of these subjects (such as 149, in Figure 5), it appears there is a clear shift upward compared to the normal !FreeSurfer anatomical space. <<BR>>

{{attachment:149_shift.png||height="750"}} <<BR>>
'''Figure 5:''' Samseg overlaid over the orig.mgz for subject 149 <<BR>> 

When the outlier subjects are removed, however, the Dice coefficient values for the Buckner 40 are similar to that of bert  (Figure 6). <<BR>>
{{attachment:dice_buckner40_name_no_outliers.png||height="750"}} <<BR>>
'''Figure 6:''' Dice Coefficient of !FreeSurfer labels for Buckner40, with incorrect subjects removed <<BR>> 



== Future directions ==
Meeting on 1 March 2016: Koen met with Nick, Doug and Lee to discuss these results, and was pointed to the data.  He had an idea what may be causing the alignment problems with the Buckner 40 (may be related to affine registration step in the beginning of the processing stream, which currently uses spm). His initial plans were to inspect the code base and try some fixes to resolve this issue by end of May 2016.


== Data and script location ==
 * Base directory:
{{{
/autofs/eris/cmet/morpho/samseg/test_2016-03-01
}}}

 * Scripts (including {{{samseg}}} to run the computation):
{{{
/autofs/eris/cmet/morpho/samseg/test_2016-03-01/scripts
}}}

 * Buckner 40 samseg (each subject's folder only includes the orig.mgz and aseg.mgz, not the complete !FreeSurfer output):
{{{
/autofs/eris/cmet/morpho/samseg/test_2016-03-01/buckner40_8threads/???/mri/samseg/segSubSpace.mgz
}}}

 * Graphs and figures:
{{{
/autofs/eris/cmet/morpho/samseg/test_2016-03-01/figures
}}}
