## page was renamed from FsTutorial/MulitModalRegistration
The purpose of this tutorial is to get you acquainted with the concepts need to perform multi-modal integration in FreeSurfer using fMRI and DTI analysis. You will not learn how to perform fMRI or DTI analysis here; that knowledge is already assumed. The fMRI makes use of data from the Functional Biomedical Informatics Research Network (fBIRN, www.nbirn.net). 


<<TableOfContents>>

= Registration =

All the commands in this section should be run from this directory
{{{
cd mmtut/fmri/fbirn-101
}}}

== Basic Manual Registration ==

The purpose of this exercise is to:
  1. Familiarize you with the tkregister2 command interface. 
  1. Show you how to make manual adjustments to the registration.
  1. Show you what a bad registration is and how hard it is to fix manually.

First, load a functional volume with the anatomical volume using tkregister2:

{{{
tkregister2 --mov template.nii --s fbirn-anat-101.v4 \
 --regheader --reg myregister.dat --surf 
}}}

The FreeSurfer subject name  is "fbirn-anat-101.v4". -\-regheader
indicates that tkregister2 should assume that the volumes are already
in registration. myregister.dat is the output registration (does not
exist yet). 

This should bring up an interface that looks like this:

PIC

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

{{{
  bbregister --mov template.nii --bold \
    --s fbirn-anat-101.v4 \
    --init-fsl --reg register.dat
}}}

Notes:
  1. --bold indicates that the template has bold/T2 contrast (meaning that gray matter is brighter than white matter).
  1. --init-fsl indicates that the program should use [http://www.fmrib.ox.ac.uk/fsl|FSL FLIRT]. You must have FSL installed.
  1. register.dat is the output file
  1. This will take about 5 min.

== View Automatic Registration ==

Look at the register.dat text file created:
{{{
cat register.dat
}}}
Click here to see example. 

Load a functional volume with the anatomical volume specifying
the recently created automatic registration:

{{{
tkregister2 --mov template.nii --reg register.dat --surf 
}}}

Command-line Notes:
  1. The subject is not specified since it is in the register.dat
  1. --regheader is not used

Things to do:
  1. How does it look compared to your manual registration above? Can you make it any better?
