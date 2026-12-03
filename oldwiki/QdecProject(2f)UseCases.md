#acl LcnGroup:read,write,delete,revert

[[QdecProject|top]]

== Use Case Analysis ==
A use case analysis addresses the most obvious of questions: who needs the software, and what are they going to do with it.  Specifying implementation details is avoided.

The qdec tool is intended for use by the brain researcher who is already trained in the Freesurfer processing stream, and knowledeable of the type of data it produces, particularly the cortical surface data (such as thickness) and volumetric data.  The qdec tool is intended to save the researcher 'drudgery' time, that of creating files which can be programmatically made (the FSDG file and contrast vectors).  The researcher is still required to know what qdec is essentially doing underneath, so that he/she has some confidence in their hypothesis testing work (making use of qdec).

Here is a list of users of qdec at the NMR Center, from which use cases are developed:

 * Bruce Fischl
 * Doug Greve
 * David Salat
 * Brad Dickerson
 * Jenni Pacheco
 * Allison Stevens
 * Sita Kakunoori
 * Randy Gollub
 * Nouchine Hadjikhani

=== General Case ===

The general usage case is documented in detail in the [[FsTutorial/QdecGroupAnalysis|Qdec Group Analysis tutorial]].  It follows this general workflow:

 1. Researcher uses recon-all to create the cortical surface data for all the subjects under study. (This step is outside the scope of qdec).
 1. The researcher formulates some hypothesis about the data that they would like to test, for instance, subject age versus subject cortical thickness (again, this is outside the scope of the qdec).
 1. The researcher starts the qdec application, which opens a GUI window.  Qdec functionality may also reside in a web-interface, behaving nearly the same as the desktop app.
 1. The set of subjects is selected by some means, possibly by merely opening a file containing the data on the subjects under study, or possibly by a more complex database querying mechanism (XNAT).
 1. Upon 'selection' of the subjects, the data available for each subject, confounds, and error types drive the creation of drop-down menus allowing the user to select which effects should be incorporated into their hypothesis model.
 1. Once the effects are selected, the user presses an 'Analyze' button, which initiates the following sequence of work (conducted by the underlying 'stats engine' ala mri_glmfit):
  1. creates the FSGD file (containing the X and A matrices)
  1. formulates appropriate mri_glmfit command-line input and launches that command
  1. upon successful completion of the mri_glmfit command, the results are written to a temporary directory, from which a viewer can display the results.
 1. The researcher may repeat steps 4 to 6 based on a revised hypothesis.

The use cases to follow specify specific usage instances, most of which are unique, driving specific qdec requirements.

=== Use Case: Thickness vs. subcortical volume, regressing age ===
(jenni)

HBM project. Manually created FSGD (.txt) and contrast (.mat) files are found here: /autofs/space/dijon_023/users/jpacheco/jlp_hbm_poster/glm_corrected

=== Use Case: Thickness vs. parcellation volume, no factor regressed ===
(david)

WMPARC.  See /autofs/space/dijon_028/users/jpacheco/new_stream_buckner/DHS/glm

=== Use Case: Multiple classes, regressed by age ===
(jenni)

MIND.  See /autofs/space/dijon_035/users/jpacheco/mind_analysis/JP_mind_analysis

=== Use Case: Slicer3 integration ===

See [[http://wiki.na-mic.org/Wiki/index.php/Projects/Slicer3/2007_Project_Week_QDEC_Slicer3_Integration|QDEC Slicer3 Integration]]

=== Use Case: XNAT client-server architecture ===
(tim olsen and dan marcus, Wash. U.)

See [[QdecProject/Xnat]]
