## page was renamed from FsTutorial/MultiModalRegistration
[[FsTutorial|Back to Tutorial Top]]<<BR>>
[[FsTutorial/MultiModal_tktools|Back to Multimodal Top]]

Other Multimodal Tutorials:
[[FsTutorial/MultiModalDtiIndividual_tktools|B. Individual DTI Integration]], 
[[FsTutorial/MultiModalFmriIndividual_tktools|C. Individual fMRI Integration]], 
[[FsTutorial/MultiModalFmriGroup_tktools|D. Surface-based Group fMRI Analysis]] <<BR>>

The purpose of this tutorial is to get you acquainted with the concepts need to perform multi-modal integration in FreeSurfer using fMRI and DTI analysis. You will not learn how to perform fMRI or DTI analysis here; that knowledge is already assumed. The fMRI makes use of data from the Functional Biomedical Informatics Research Network (fBIRN, www.nbirn.net). 


<<TableOfContents>>

= Registration =
== Preparations ==
=== If You're at an Organized Course ===
If you are taking one of the formally organized courses, everything has been set up for you on the provided laptop. The only thing you will need to do is run the following commands in ''every'' '''new''' terminal window (aka shell) you open throughout this  tutorial. Copy and paste the commands below to get started:

{{{
setenv SUBJECTS_DIR $TUTORIAL_DATA/buckner_data/tutorial_subjs
cd $SUBJECTS_DIR/multimodal/fmri/fbirn-101
}}}
''To copy: Highlight the command in the box above, right click and select copy (or use keyboard shortcut Ctrl+c), then use the middle button of your mouse to click inside the terminal window (this will paste the command). Press enter to run the command.''

These two commands set the SUBJECTS_DIR variable to the directory where the data is stored and then navigates into this directory. You can now skip ahead to the tutorial (below the gray line).

=== If You're not at an Organized Course ===
If you are '''NOT''' taking one of the formally organized courses, then to follow this exercise exactly be sure you've downloaded the [[FsTutorial/Data|tutorial data set]] before you begin. If you choose not to download the data set you can follow these instructions on your own data, but you will have to substitute your own specific paths and subject names. These are the commands that you need to run before getting started:

{{{
tcsh
source your_freesurfer_dir/SetUpFreeSurfer.csh
setenv SUBJECTS_DIR $TUTORIAL_DATA/buckner_data/tutorial_subjs
cd $SUBJECTS_DIR/multimodal/fmri/fbirn-101
}}}
Notice the command to open tcsh.  If you are already running the tcsh command shell, then the 'tcsh' command is not necessary. If you are not using the tutorial data you should set your {{{SUBJECTS_DIR}}} to the directory in which the recon(s) of the subject(s) you will use for this tutorial are located.

--------

== Basic Manual Registration ==

The purpose of this exercise is to:
  1. Familiarize you with the tkregister2 command interface. 
  1. Show you how to make manual adjustments to the registration.
  1. Show you what a bad registration is and how hard it is to fix manually.

First, load a functional volume with the anatomical volume using tkregister2:

----
{{{
tkregister2 --mov template.nii --s fbirn-anat-101.v4 \
 --regheader --reg myregister.dat --surf 
}}}
----

The FreeSurfer subject name  is "fbirn-anat-101.v4". --regheader
indicates that tkregister2 should assume that the volumes are already
in registration. myregister.dat is the output registration (does not
exist yet). 

This should bring up an interface that looks like this:

{{attachment:Registration.jpg}}

 1. The gray scale image is the functional. 
 1. The green line is the white surface. 
 1. Note that they are not at all in alignment.
 1. Gray matter and CSF are bright while white matter is dark.

Things to do:

 1. Click in the image window and hit the 's' key to toggle the surface on and off.
 1. Click on the "COMPARE" button to toggle between the functional and the anatomical. Note that the green surface is aligned with the anatomical. 
 1. Change orientation by clicking on the "CORONAL", "SAGITTAL", and "HORIZONTAL" buttons. 
 1. NOTE: DO NOT SPEND MORE THAN 5min DOING THIS STEP! Attempt to register the functional manually by adjusting the "TRANSLATE BRAIN" and "ROTATE BRAIN" sliders. Do NOT use "SCALE BRAIN".
 1. You can hit the "SAVE REG" button at any time to save a registration. If you hit it again, it will ask you if it is ok to overwrite it (it is).

== Automatic Registration ==

The purpose of this exercise is to show you how to use the automatic
registration program (bbregister). To run, cut and paste this command
into your shell:

----
{{{
  bbregister --mov template.nii --bold \
    --s fbirn-anat-101.v4 \
    --init-fsl --reg register.dat
}}}
----

Notes:
  1. --bold indicates that the template has bold/T2 contrast (meaning that gray matter is brighter than white matter).
  1. --init-fsl indicates that the program should use [[http://www.fmrib.ox.ac.uk/fsl|FSL FLIRT]]. You must have FSL installed.
  1. register.dat is the output file
  1. This will take about 5 min (the same amount of time you spent manually, right?)

== View Automatic Registration ==

Look at the register.dat text file created:
----
{{{
cat register.dat
}}}
----
Click [[FsTutorial/MultiModalRegistration/RegisterFile|here]] to see an example. 

Load a functional volume with the anatomical volume specifying
the recently created automatic registration:

----
{{{
tkregister2 --mov template.nii --reg register.dat --surf 
}}}
----

{{attachment:registerafter.jpg}}

Command-line Notes:
  1. The subject is not specified since it is in the register.dat
  1. --regheader is not used

Things to do or try:
  1. How does it look compared to your manual registration above? Can you make it any better?

Other Multimodal Tutorials:
[[FsTutorial/MultiModalDtiIndividual_tktools|B. Individual DTI Integration]], 
[[FsTutorial/MultiModalFmriIndividual_tktools|C. Individual fMRI Integration]], 
[[FsTutorial/MultiModalFmriGroup_tktools|D. Surface-based Group fMRI Analysis]] <<BR>>
