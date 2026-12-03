## page was renamed from FsFastGroupLevel/ClusterSummaryRh
Output of mri_glmfit-sim for a right hemisphere surface-based fMRI analysis (encode-v-base contrast):
{{{
# ClusterNo  Max   VtxMax   Size(mm^2)  MNIX   MNIY   MNIZ    CWP    CWPLow    CWPHi   NVtxs   Annot
   1       11.715   49595   6662.82     43.5  -79.4   -5.1  0.00010  0.00000  0.00020  9847  lateraloccipital
}}}

 * Much of the header has been removed for clarity
 * Max = maximum voxel-wise signifiance in the cluster
 * VtxMax - vertex at the maximum
 * Size(mm2) - size of cluster in millimeters square
 * MNIX, MNIY, MNIZ  - MNI305 Coordinates 
 * CWP - p-value of the cluster (CWP=Cluster-Wise P-value)
 * CWPLow - lower 95% confidence interval of CWP
 * CWPHi - upper 95% confidence interval of CWP
 * NVtxs - number of vertices in cluster (each vertex will not have the exact same area, you can estimate mean vertex area by dividing total surface area by the number of vertices) 
 * Annot - name of annotation that maximum falls into
