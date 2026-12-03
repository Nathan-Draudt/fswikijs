[[TableOfContents]]

= Project Management =
== Questions, suggestions & info request forum ==
 * '''has an example dataset been identified?'''
  * Here is a link to the semi-official bert dataset: /autofs/space/greve_001/users/greve/subjects/bert0
  * A copy of the dataset is at: /projects/birn/hayes/bert0
 * Need a copy of the final course version of FS
 * Need access to a fresh Mac v. 10.4 for installation tests (early loan of course machine possible?)
 * have specific defects in that dataset been identified for edit exercises?
 * '''Help deciding on topics/exercises for parts 3 & 4 of tutorial (visualization of results & func overlay)'''
 * Backing up: is MGH backing up the wiki somewhere nightly? 
 * '''What may be used from the existing material?  Anything specifically out of date?'''
  * https://surfer.nmr.mgh.harvard.edu/fswiki/Installation (Existing installation page)
  * http://www.fmrib.ox.ac.uk/fslcourse/lectures/freesurfer/ (FSL material from last year)
   * Feedback about overall structure of this tutorial
  * http://surfer.nmr.mgh.harvard.edu/docs/recon-all.help.txt (Usage documentation from recon-all)
  * https://surfer.nmr.mgh.harvard.edu/docs/tkmedit_doc_010511.html (Old tkmedit documentation) 
  * https://surfer.nmr.mgh.harvard.edu/docs/tksurfer_doc.html (Old tksurfer documentation)
  * tkmedit wiki page 
  * tksurfer documentation
  * existing mris_glm page https://surfer.nmr.mgh.harvard.edu/fswiki/mris_5fglm
  * ftp://surfer.nmr.mgh.harvard.edu/pub/docs/FreeSurferTutorial.pdf (Old tutorial)

== Deliverables (in order of priority) ==
 
 * '''Exercises'''
 * '''Structured framework for the tutorial wiki'''
 * Additional effort as time allows:
  * Non-exercise informational tutorial content
  * Glossary of terms
  * Framework for software engineering/testing
 
= Tutorial Development =

== Freesurfer Tutorial Overview ==
== Installation and Setup ==
 * Installing software
  * [https://surfer.nmr.mgh.harvard.edu/fswiki/Installation Existing installation page]
  * [wiki:Self:FSTutorial/MacOSXInstallation Installation on OSX]
  * Setting up environment
   * Create subject directories (mksubjectdirs)
== Tutorial Part I: Morphometry and Reconstruction ==
 * Introduction to Morphometry and Reconstruction
  * Motivations
  * Cover recon-all, csurf, tkmedit, tksurfer
  * Exercise: open both TkMedit and TkSurfer (navigate, reorient, spec anatomical point in one and goto in other) [wiki:Self:FSTutorial/TkMeditTutorial tkmedit tutorial]
 * Data Reconstruction
  * Stage 0: Convert scans to mgz/COR format
   * Exercise: take DICOM vol; run `mksubjectdirs`; use `mri_convert`; use  `tkmedit subjid orig`  to view 
  * Stage 1: Preprocessing
   * Motion correction, 
   * spatial normalization: Talairach, 
   * intensity normalization, 
   * skull stripping, 
   * segmentation 
   * Troubleshooting 
   * [wiki:Self:FSTutorial/ViewVolumes Exercise: view each of the volumes produced in Stage 1 in TkMedit / TkSurfer] 
  * Stage 2: InitSurf
   * Cut (cuts LH/RH), Fill (WM/GM/CSF?), Tessellate, Smooth, Inflate
   * Exercise: view trouble-free Stage 2 output with TkMedit
   * [wiki:Self:FSTutorial/FixingDefects Exercise: Recognizing and fixing Topological Defects with TkMedit and TkSurfer]
   * [wiki:Self:FSTutorial/WatershedTutorial Exercise: Fixing bad skull stripping results]
   * Troubleshooting guide: common topology defects and their manual repair
  * Stage 3:Topology 
   * Automatic topology defect correction
  * Stage 4:
   * 4a: Final surfaces
   * 4b: Spherical morphometry
   * 4c: Image flattening
   * Troubleshooting

== Tutorial Part II: Group Analysis ==
mris_glm performs inter-subject/group averaging and inference on the CorticalSurface by fitting a general linear model (GLM) at each vertex 

[https://surfer.nmr.mgh.harvard.edu/fswiki/mris_5fglm Existing mris_glm page]

 * Introduction to Group Analysis
  * Motivations
  * mris_glm processing pipeline overview
  * General Linear Model: [http://www.statsoft.com/textbook/stglm.html mathematical background]
  * mris_glm command-line arguments
 * Estimation (stage 1)
  * Freesurfer group descriptor file (FSGDF)
   * setting up a design matrix
   * Exercise: for the given design, set up an FSGD file
  * Output created - volumes
 * Inference (stage 2)
  * Testing hypotheses with contrasts
  * Exercise: specify contrast vectors to test certain hypotheses
  * Exercise: set up an FSGD file to perform a paired T-test
  * Exercise: for a given contrast vector, construct command line for mris_glm
 * Troubleshooting
 * Output created

== Tutorial Part III: Visualization and Inspection of Results ==
using Tksurfer to visualize and inspect parametric maps overlayed on the cortical surface.
 * Introduction to Visualization and Inspection
 * Tksurfer overview
 * Overlaying parametric maps
 * Output and plotting
  * Exercise?
 * Defining an ROI
  * Exercise?
 * Measurements
  * Exercise?
 * Troubleshooting

== Tutorial Part IV: Registration and Overlay of Functional Activation Maps ==
 * Tkregister2 overview?
 * Registering two volumes with SPM?
 * Registering two volumes with FSL?
 * Registering two volumes with FS-FAST?
  * Exercise
 
 
