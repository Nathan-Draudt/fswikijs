#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

''Author(s): Christian Thode Larsen, Nick Schmansky''

'''See: [[Samseg]]'''

= Samseg Affine Registration =

This page documents one front of the work on [[Samseg]], where a replacement is needed for the SPM registration tool currently used, for licensing and Matlab-decoupling reasons.

== State of the game ==

UPDATE: Koens method now works and is better than all alternatives. As such, we do not need to explore alternative affine registration approaches any longer.

== Initializing the mesh ==

Samseg depends on a template to image transformation, in order to compute how the mesh prior nodes should be transformed into the 3D image space. To obtain this transformation, we depend on a template image which exist in mni space. 

We follow this general approach:
 * First, align the template roughly to the image by computing a rigid transform using center of gravity.
 * Then, do a rigid (6 dof)  registration to rotate and translate the template.
 * Finally, do an affine (12 dof) registration to adjust for size + realign.

== Choosing registration method ==

Requirements:
 * Registration method does not have a license which will conflict with CMET.
 * Registration aligns the template "properly" in 80% or more cases.

=== Long term ===


Koen is working on an approach to obtaining an affine(ish) transform by performing an optimization of a "boiled down" samseg model. Specifically, it alternates between mesh displacement in a rigid fashion and structure segmentation. In this way, the registration improves because it's informed by the brain structures. This is the ideal solution, because it operates within the existing framework (expectation maximization of a generative model). This method may or may not be sufficient and/or fast. Until 'done', this means:
 * A "fast" and robust "standard" registration for obtaining the affine is needed,
 * The affine "may" be necessary to initialize the more sophisticated affine estimation Koen is working on.


=== Previously tested methods ===

 * FLIRT: Works like a charm typically, but does not hold a CMET compatible license
 * kvlRegister: Works well, but is deprecated and on it's way out of the repos.


== Elastix ==
Elastix is a [[http://elastix.isi.uu.nl/legal.php|free to use]] tool for linear and non-linear image registration. For now, this will be our method of focus.

=== General use ===

To use elastix in general, the following steps must be performed on the machine that is to run samseg:
 * the package must be downloaded from: http://elastix.isi.uu.nl/download.php
 * the binaries (elastix and transformix) must be in a bin directly added to the PATH environment variable
 * a library file, libANNlib.so, must be placed in a lib directory which is added to the LD_LIBRARY_PATH environment variable

=== non standard template in mni space ===

The standard mni305 template suffers from a lack of neck and skull. This can affect the initial transform because it 'scales up' the brain to "fill out" these areas. To overcome this problem, a modified template (also in mni305 space) was made by averaging the 39 buckner subjects and then convolving the average image with a gaussian kernel. This template has proven (tests by clarsen) to work pretty well, but more work may be needed. There's no "optimal" solution to this other than trial and error.

=== using parameters and template tested by clarsen ===

Relevant files can be found in the elastix folder of our shared samseg testing area.

The following environment variables must be set, in order for the modified run_samseg.m to work (see setup-env on oribi for example values):
 * ELASTIX_TEMPLATE_NAME - the full path to the template to use.
 * ELASTIX_EXTRA_TEMPLATE_NAME - an extra template which the elastix estimated transform will be applied to. Code currently depends on this one to be the cropped, automasked mni template for initializing samseg
 * ELASTIX_RIGID_PARAMS - the full path to the txt file which contains the parameters for a rigid elastix transformation
 * ELASTIX_AFFINE_PARAMS - the full path to the txt file which contains the parameters for an affine elastix transformation.
 * SAMSEG_COREG_INIT - elastix | spm | samseg - which init method to use for estimating the affine mesh transform.

To test things (e.g.):
 * source elastix/setup-env
 * run (freshly compiled) elastix/freesurfer/matlab/samseg/samseg (with --bin)

=== TODO ===
 * Compile 4.8 without OpenCL support. The binary from the website enforces this dependency (since 4.8). This is really not smart for non gpu machines... no apparent flag to disable at runtime.
 * Replace 4.7 with 4.8.
