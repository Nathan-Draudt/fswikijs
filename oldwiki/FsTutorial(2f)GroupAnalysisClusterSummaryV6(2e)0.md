Surface-based Cluster Summary Table as created by mri_glmfit-sim.

 1. Lines that begin with '#' are comments
 1. Each data line is a cluster
 1. There are 19 clusters
 1. The value in the first column is the cluster number, which allows linking to the annotation.
 1. Max indicates the maximum -log10(pvalue) in the cluster
 1. !VtxMax is the vertex number at the maximum
 1. Size - surface area (mm^2) of cluster
 1. Tal(XYZ) is the talairach (MNI305) coordinate of the maximum
 1. CWP - clusterwise p-value. This is the p-value of the cluster
 1. CWPLow and CWPHi - 90% confidence interval for CWP
 1. NVtxs  - number of vertices in cluster (each vertex will not have the exact  same area, you can estimate mean vertex area by dividing total surface  area by the number of vertices)

Eg, the 13th cluster has a pvalue of p<.0002.

{{{
# Cluster Growing Summary (mri_surfcluster)
# $Id: mri_surfcluster.c,v 1.57.2.3 2016/11/17 18:19:42 zkaufman Exp $
# $Id: mrisurf.c,v 1.781.2.6 2016/12/27 16:47:14 zkaufman Exp $
# CreationTime 2017/03/23-18:36:47-GMT
# cmdline mri_surfcluster.bin --in lh.gender_age.glmdir/lh-Avg-thickness-age-Cor
/sig.mgh --mask lh.gender_age.glmdir/mask.mgh --cwsig lh.gender_age.glmdir/lh-Av
g-thickness-age-Cor/cache.th40.neg.sig.cluster.mgh --sum lh.gender_age.glmdir/lh
-Avg-thickness-age-Cor/cache.th40.neg.sig.cluster.summary --ocn lh.gender_age.gl
mdir/lh-Avg-thickness-age-Cor/cache.th40.neg.sig.ocn.mgh --annot aparc --cwpvalt
hresh 0.05 --o lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/cache.th40.neg.sig.
masked.mgh --no-fixmni --csd /home/nmrclass/freesurfer/average/mult-comp-cor/fsa
verage/lh/cortex/fwhm14/neg/th40/mc-z.csd --csdpdf lh.gender_age.glmdir/lh-Avg-t
hickness-age-Cor/cache.th40.neg.pdf.dat --vwsig lh.gender_age.glmdir/lh-Avg-thic
kness-age-Cor/cache.th40.neg.sig.voxel.mgh --vwsigmax lh.gender_age.glmdir/lh-Av
g-thickness-age-Cor/cache.th40.neg.sig.voxel.max.dat --oannot lh.gender_age.glmd
ir/lh-Avg-thickness-age-Cor/cache.th40.neg.sig.ocn.annot --bonferroni 2 --surf w
hite
# cwd /home/nmrclass/freesurfer/subjects/tutorial_data/buckner_data/tutorial_sub
js/group_analysis_tutorial/glm
# sysname  Linux
# hostname nmrclass29
# machine  x86_64
# FixVertexAreaFlag 1
# FixSurfClusterArea 1
#
# Input      lh.gender_age.glmdir/lh-Avg-thickness-age-Cor/sig.mgh
# Frame Number      0
# srcsubj fsaverage
# hemi lh
# surface white
# group_avg_surface_area 82220
# group_avg_vtxarea_loaded 1
# annot aparc
# SUBJECTS_DIR /home/nmrclass/freesurfer/subjects/tutorial_data/buckner_data/tut
orial_subjs/group_analysis_tutorial
# SearchSpace_mm2 75710.8
# SearchSpace_vtx 148175
# Bonferroni 2
# Minimum Threshold 4
# Maximum Threshold infinity
# Threshold Sign    neg
# AdjustThreshWhenOneTail 1
# CW PValue Threshold: 0.05
# Area Threshold    0 mm^2
# CSD thresh  4.000000
# CSD nreps    10000
# CSD simtype  null-z
# CSD contrast NA
# CSD confint  90.000000
# Overall max 1.50766 at vertex 37716
# Overall min -12.379 at vertex 41069
# NClusters          19
# FixMNI = 0
#
# ClusterNo  Max   VtxMax   Size(mm^2)  MNIX   MNIY   MNIZ    CWP    CWPLow    CWPHi   NVtxs    WghtVtx   Annot
   1      -12.379   41069  11218.50    -32.8  -32.1   16.5  0.00020  0.00000  0.00040  24193  -136775.98  insula
   2      -12.091    1114   5991.00    -11.9   34.5   26.1  0.00020  0.00000  0.00040  11538   -64281.18  superiorfrontal
   3       -8.409   34281    916.85    -13.6  -85.2    5.8  0.00020  0.00000  0.00040   1887    -9482.97  pericalcarine
   4       -6.822  108733    872.39    -28.7  -54.5   52.5  0.00020  0.00000  0.00040   1979    -9096.35  superiorparietal
   5       -8.037   95822    799.11    -33.8  -44.3   38.3  0.00020  0.00000  0.00040   2186   -10233.78  superiorparietal
   6       -6.828   20835    733.60    -58.5  -35.1   38.6  0.00020  0.00000  0.00040   1663    -7701.13  supramarginal
   7       -5.977   61660    617.52    -32.6  -76.1   20.8  0.00020  0.00000  0.00040   1157    -5096.85  inferiorparietal
   8       -6.806  142120    474.41    -57.9  -38.7    6.0  0.00020  0.00000  0.00040   1147    -5580.88  bankssts
   9       -5.467   90409    407.56    -42.2  -67.8   -2.7  0.00020  0.00000  000040    772     -3354.38  lateraloccipital
  10       -5.845  130919    322.16    -27.4  -47.7   -5.4  0.00020  0.00000  0.00040    701    -3178.22  lingual
  11       -6.651  120331    321.09    -20.3  -67.9   23.8  0.00020  0.00000  0.00040    625    -3016.32  precuneus
  12       -6.429  135313    268.70    -43.2  -50.9   10.8  0.00020  0.00000  0.00040    598    -2730.50  bankssts
  13       -5.835  157033    201.22    -59.0  -58.0    0.6  0.00020  0.00000  0.00040    360    -1614.40  middletemporal
  14       -5.548   81927    147.05     -9.1  -21.2   59.9  0.00200  0.00120  0.00280    346    -1555.27  paracentral
  15       -4.918   49292    130.85     -6.1  -68.0   43.2  0.00599  0.00459  0.00739    276    -1163.05  precuneus
  16       -4.887   15679    124.65    -46.7  -43.1  -16.6  0.00679  0.00539  0.00838    218     -921.82  inferiortemporal
  17       -5.215    1499    121.13    -11.5  -56.8   55.7  0.00778  0.00619  0.00938    276    -1187.77  precuneus
  18       -4.482   93754     94.12    -50.1  -54.0   43.2  0.01990  0.01732  0.02247    228     -921.19  supramarginal
  19       -4.522   89148     80.14    -26.9   21.6  -13.5  0.03509  0.03174  0.03842    201     -818.25  lateralorbitofrontal
}}}
