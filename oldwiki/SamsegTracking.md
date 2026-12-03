#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''
= Tracking of Samseg Development and Testing =
== Introduction ==
'''SAMseg''' is the general name of the processing stream intended to replace the subcortical segmentation stream in FreeSurfer, including some of the intensity correction and skull stripping steps preceding mri_ca_register/label.
SAMseg is an acronym for Sequence-Adaptive Multimodal Segmentation, and is based on the work of Oula Puonti, Juan Eugenio Iglesias and Koen Van Leemput: [[http://orbit.dtu.dk/files/127427974/Fast_and_sequence_adaptive.pdf|Fast and Sequence-Adaptive Whole-Brain Segmentation Using Parametric Bayesian Modeling]] and [[http://www.sciencedirect.com/science/MiamiMultiMediaURL/1-s2.0-S1053811916304724/1-s2.0-S1053811916304724-mmc1.pdf/272508/html/S1053811916304724/67aa91bd097a5d4207be6a12a0f9b7a6/mmc1.pdf|supplementary material]]
Work on Samseg is driven by three distinct grant aims:
 1. Doug Greve, FreeSurfer Maintenance R01: Replacement of the current FreeSurfer segmentation stream with one that is faster, and most importantly accepts multimodal data.  This grant is also funding acquisition of subject data to compose a new multi-modal, labeled atlas, in addition to algorithm development.
 2. CorticoMetrics, Morphometry Phase II SBIR: Replacement of the current FS seg stream with one that is faster, but still based solely on T1-weighted input, and using the existing FS atlas.  As such, it is a technical milestone of the Maintenance grant, but one conducted by CorticoMetrics in its grant with the sole focus on speed of execution relative to current freesurfer.
 3. Andre van der Kouwe, FS on-the-scanner (future submission): The ability to generate structure segmentations in near-real-time on an MRI scanner (or GPU'd extension), possibly accepting lower-res data and less-than current FS quality segmentations (in the name of identifying FOV of structures to acquire in a scan session).
This page is intended to document the multiple fronts of work composing these aims.
== Project Fronts ==
 * Evaluate existing Samseg tools - See [[SamsegEvaluationMarch2016]]
 * Bring Samseg tools into FS repository - See [[SamsegBuildAndRun]]
 * Replacement of SPM registration tool - See [[SamsegAffine]]
 * Testing of Samseg-T1 against FS aseg - See [[SamsegTesting]]
 * Python port: matlab and C++ to Python - [[SamsegPython]]
 * Parameter tuning: [[SamsegTesting/Tuning]]
 * Subject acquisition
