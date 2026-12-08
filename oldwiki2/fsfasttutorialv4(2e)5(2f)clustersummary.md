## page was renamed from FsFastTutorial/ClusterSummary
{{{
# Cluster Growing Summary (mri_volcluster)
# $Id: mri_volcluster.c,v 1.38.2.3 2009/01/16 02:26:36 greve Exp $
# cwd /autofs/space/crash_003/users/greve/fsfast-tut-051409/fsfast-tutorial/fb1-analysis-study/group-analysis-tut/sm-gamma-fwhm5/odd-v-0
# cmdline mri_volcluster --in tal.rfx.osgm/osgm/sig.nii --mask tal.rfx.osgm/mask.nii --maskthresh 0.5 --fsaverage --fwhmdat tal.rfx.osgm/fwhm.dat --thmin 2 --cwpvalthresh 0.1 --sum tal.rfx.osgm/osgm/cluster.sum --out tal.rfx.osgm/osgm/sig.cluster.nii --ocn tal.rfx.osgm/osgm/ocn.cluster.nii --cwsig tal.rfx.osgm/osgm/cwsig.cluster.nii --sign pos 
# sysname  Linux
# hostname crash
# machine  x86_64
# user     greve
# Input Volume:      tal.rfx.osgm/osgm/sig.nii
# Frame Number:      0
# Minimum Threshold: 2
# Maximum Threshold: inifinity
# Threshold Sign:    pos
# AdjustThreshWhenOneTail 1
# CW PValue Threshold: 0.1 
# Size Threshold:    0 mm^3
# Size Threshold:    0 voxels
# Voxel Size:        8 mm^3
# Registration:      /usr/local/freesurfer/stable4/average/mni305.cor.subfov2.reg
# Mask Vol:          tal.rfx.osgm/mask.nii
# Mask Thresh:       0.500000
# Mask Sign:         abs
# Mask Invert:       0
# AllowDiag:         0
# NClusters          4
# FWHM        7.565099
# 
# Reporting Coordinates in Talairach Space
# Cluster   Size(n)   Size(mm^3)     TalX   TalY    TalZ              Max#   GRFCWP
  1        7216      57728.0     -21.78  -10.90   73.32           6.28071  0.00000
  2        6378      51024.0     -15.84  -50.29  -15.15           5.77028  0.00000
  3         995       7960.0      39.60  -17.72   53.40           5.61730  0.00000
  4         675       5400.0       3.96   -1.85   59.97           4.76164  0.00001

}}}
