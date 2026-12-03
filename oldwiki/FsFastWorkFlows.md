[[FreeSurferWiki|top]]

= FS-Fast Work Flows =

 * FsFastAnlysisBySteps 
 * FsFastFunctionalConnectivityWalkthrough

== Overview and Data Hierarchy ==

 * FsFastOverview

== Importing the Data into the FSFAST Hierarchy ==
 1. FsFastUnpackData
 1. FsFastLinkAnatData
 1. FsFastCreateParadigmFile

== First-Level (Individual)Analysis ==
 1. FsFastPreprocessData
 1. FsFastRegisterToStructural
 1. FsFastFirstLevelAnalysis
 1. FsFastComputeIndividualStatistics
 1. FsFastVisualizeIndividualVolume
 1. FsFastVisualizeIndividualSurface

== Higher-Level (Group) Analysis ==
 * FsFastGroupAnalysisOverview

== GroupVolumeAnalysis ==
 * AssembleData (isxconcat-sess)
 * GlmAnalysis (mri_glmfit) 
 * CorrectionMultipleComparisons (Cluster Analysis)

=== MISC (old) ===

 * FsFastGroupVolumeRandomEffectsAnalysis
 * FsFastGroupSurfaceRandomEffectsAnalysis

 * FsFastGroupVolumeFixedEffectsAnalysis
 * FsFastGroupSurfaceFixedEffectsAnalysis

 * FsFastGroupVolumeRoiAnalysis
 * FsFastGroupSurfaceRoiAnalysis

 * FsFastInterGroupVolumeComparison
 * FsFastInterGroupSurfaceComparison

 * FsFastIndividualAnalysis
 * FsFastIndividualRetinotopyAnalysis
 * FsFastAbBlockedAnalysis
