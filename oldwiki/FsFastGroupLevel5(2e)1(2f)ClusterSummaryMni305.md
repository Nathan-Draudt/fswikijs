## page was renamed from FsFastGroupLevel/ClusterSummaryMni305
Output of mri_glmfit-sim for a subcortical volume-based (MNI305) fMRI analysis (encode-v-base contrast):

{{{
# Cluster   Size(n)   Size(mm^3)     MNIX   MNIY    MNIZ              Max#   GRFCWP
  1         173       1384.0     -22.00  -35.00   -3.00           7.99624  0.00249  Left-Thalamus-Proper
  2         351       2808.0     -38.00  -35.00  -15.00           6.61865  0.00003  Left-Cerebral-White-Matter
  3         191       1528.0      48.00  -65.00  -27.00           6.28584  0.00149  Unknown
  4         177       1416.0      -4.00  -29.00   -3.00           5.81252  0.00222  Brain-Stem
  5         207       1656.0      36.00  -25.00  -13.00           5.24573  0.00096  Right-Hippocampus
}}}

 * Much of the header has been removed for clarity
 * Size(n) - number of voxels in cluster
 * Size(mm3) - size of cluster in millimeters cubed
 * MNIX, MNIY, MNIZ  - MNI305 Coordinates of the maximum
 * Max = maximum voxel-wise signifiance in the cluster
 * GRRFCWP - p-value of the cluster (CWP=Cluster-Wise P-value)
 * Last column is the approximate segmentation ID
