## page was renamed from ProjectBiasCorrect
#acl WikiUserGroup:read,write,delete,revert All:
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Project-IIC.aspx
----
<<BR>>
<<BR>>

= Project IIC (Intensity Inhomogeneity Correction) =

== Overview ==
In this project, the N3 nu_correct bias correction utility from the MNI [1] is to be replaced with a C++ implementation of the bias field correction presented in [2].  There are two primary reasons: 1. as discussed and motivated in [4], the N3 algorithm is actually a somewhat heuristically hacked version of the model presented in [2]; and 2. inclusion of the MNI package in FreeSurfer creates maintenance issues in terms of distribution.  Secondary reasons include: 1. career motivation on the part of C.Larsens PhD to port his current matlab implementation to C++ for the purpose of FS integration, and summer intern project for B.Lewin; 2. commercial licensing reasons (having locally implemented code is free-est); and 3. long-term plans to integrate bias-correction with tissue segmentation (which is available for free using the model presented in [2]).

Note that reason #2, detachment of the MNI package from FreeSurfer, could be achieved by using an ITK implementation of N3, called N4ITK [3].  However, N4ITK suffers from the same deficiencies as N3 [4], and given that [2] already exist in Matlab, porting the Matlab code makes more sense.

== Requirements ==
The output of the project is a binary to be included in the FreeSurfer distribution, named 'mri_iic' (MRI Intensity Inhomogeneity Correction), which has this synopsis:
{{{
mri_iic [required flags] [optional flags] input_vol output_vol [output_segment]
}}}
where the input_vol is the T1-weighted MRI volume that is bias-uncorrected, and output_vol is the bias-corrected MRI volume.  Required flags specify the type of algorithm to use: 
 * To be added

== Test Methodology ==
Bias correction can be evaluated in a few different ways:
 * compare the stddev of the white matter intensity profile of the nu.mgz file created by an existing method and by the new method.  the wm.mgz (white matter segmentation file) is necessary to do this.  a smaller stddev is better.
 * compare against the SPM white matter segmentation tool (which performs its own bias correction stage)
 * look at cases (subjects) where the temporal lobe is particularly inhomogenous (due to the difficulty imaging that region in general), comparing wm in temporal lobe to other regions. 
 * try on 7T scans, which generally need a lot of bias correction

== Test Cases ==
=== Simulated data ===
as used in [2]
=== ADNI60/Bucker40/OASIS ===
==== matlab impl ====
==== nu_correct ====
==== N4ITK ====
==== FS stats significance testing ====

== High-Level Design ==
flow chart, equations and modules

== Low-Level Design ==
classes:
 * TensorCubicSmoothing
   - Smoothing object
 * Matrix3d
   - easy interface for dealing with 3 dimensional matrices
   - uses vnl internally and gives easy access to 2 dimensional 'slices'

== Maintenance ==
how to build and maintain this code, targeted at a sw engineer not working on the project

== Where things are right now ==
 As of 8/29/2014, the smoothing object (TensorCubicSmoothing) is nearly complete.  The object uses the vnl library for matrices and vectors, as well as a class called Matrix3d which creates an easy interface for interacting with 3d matrices which uses vnl internally.  All there are two functions left in the TensorCubicSmoothing class that are not written: the solve functions and expandCoefficients.  Full explanations of what happens in each can be found in TensorCubicSmoothing.h. These two functions should be relatively simple to finish.  Further testing is needed to verify that the construction of matrices AtWA and AtWr are correct.  The concern is that the ordering of the elements might be incorrect when they are finished being constructed.  If there proves to be an issue it is most likely a simple matter of switching the order of two for loops within the construct function found in TensorCubicSmoothing.cpp, which should be a very simple fix.

== Tasks ==
=== Ben ===
 * Get a feel for linear algebra and matrix operations, in particular multiplications, additions and how these can be performed in C++ using VNL
 * Play with relevant scripts provided by Christian, in order to understand how the matrices AtWA and AtWd can be efficiently computed, given the underlying problem c = (AtWA + lP)^(-1)AtWd.
 * Implement a C++ 'smoothing' object following the design agreed upon with Christian, which will handle the following:
 * Implement construction of the matrix AtWd in C++ exploiting basis function separability
 * Implement construction of the matrix AtWA in C++ exploiting basis function separability (and matrix element re-ordering).
 * Given AtWA and AtWd, solve the underlying problem given a least-square's solver (to be determined).
 * Implement a C++ main function wrapper that will handle unit tests of the implemented smoothing object and the underlying operations.
 * Verify correctness by comparison with provided scripts in Matlab.

=== Christian ===
 * Supervise Bens work technically and theoretically.
 * Provide ilustrative Matlab scripts.
 * Take over development after Ben. 

=== Nick ===
 * create mri_iic stub in source tree (dev/mri_iic)
 * create simple test scripts (mri_diff)

== References ==
[1] N3: 
 * http://www.nitrc.org/projects/nu_correct/ 
 * http://en.wikibooks.org/wiki/MINC/Tools/N3
[2] Leemput:
 * http://nmr.mgh.harvard.edu/~koen/VanLeemputTMI1999a.pdf
[3] N4ITK:
 * http://www.kitware.com/media/html/N3ITKImplementationForMRIBiasFieldCorrection.html
[4] 'N3 Bias Field Correction Explained as Baysian Modeling Method', Christian Thode Larsen, Juan Eugenio Iglesias, Koen Van Leemput  
