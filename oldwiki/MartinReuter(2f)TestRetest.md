= Test-Retest =

Location:
{{{
/autofs/space/jabba_004/users/test_dir/Test-Retest/tests
}}}

Tests:
 * Intra-Scan (not removed from scanner)
 * Intra-Session (same session, but removed from scanner)
 * Cross-Session (on different days)

Parameters Tested:
 * Gradient Unwarping (unwarp)
 * Aseg Fusion (noasegfusion, fusion default)
 * Template Type (mean, median default): these show no differences! We have only 2 time points and there the median is the mean.

== Results-ASEG ==

=== Intra-Scan no-unwarp fusion ===

||Left||Right||
|| {{attachment:intrascan-left-aseg-abs.png}} ||{{attachment:intrascan-right-aseg-abs.png}}||
||{{attachment:intrascan-left-aseg-noabs.png}}||{{attachment:intrascan-right-aseg-noabs.png}}||

=== Intra-Scan no-unwarp no-fusion ===

||Left||Right||
|| {{attachment:intrascan-left-aseg-abs-nofusion.png}} ||{{attachment:intrascan-right-aseg-abs-nofusion.png}}||
||{{attachment:intrascan-left-aseg-noabs-nofusion.png}}||{{attachment:intrascan-right-aseg-noabs-nofusion.png}}||
