#acl LcnGroup:read,write,delete,revert All:

== Primary responsibilities ==

Responsible for build, test and release of a multi-platform (Linux and Mac) software application (FreeSurfer) used in the field of brain-imaging research.  Responsibilities cover the entire software life-cycle: track software changes, ensure software quality, and govern stable releases and their maintenance.  Interface with software developers throughout this cycle to ensure consistency, reproducibility, and verifiability of the software application.

 * Build responsibilities include:
  * Monitor nightly builds
  * Maintain multi-platform builds of 3rd-party packages
  * Port to new platforms when necessary
  * Oversee and resolve source code control issues
  * Resolve public open-source build issues
  * Ensure continuing improvement in source code quality

 * Test responsibilities include:
  * Develop and execute software test plans
  * Analyze test results and recommend corrective action
  * Implement the Dart software quality system

 * Release responsibilities include:
  * Govern releases to ensure proper testing and release note documentation
  * Resolve multi-platform compatibility, installation and run-time issues
  * Maintain an issue tracking system

== Qualifications ==

BSCS or related technical degree.  Requires extensive experience working
in the Unix environment, including basic shell scripting, and general C
and C++ programming knowledge. Perl, Python and Tcl/Tk scripting
experience desired.  Unix autoconf and CVS experience desired.
Comfortable with daily interfacing with developers and end-users.

== Tasks ==

==== Daily ====
 * Check emails (originating from /space/freesurfer/scripts/build_release_type script) to ensure that all platform nightly builds  ran (no dead build machines) and were successful
 * Monitor fsdev mailing list for build failures, and when failures occur, monitor CVS check-ins for corrections, and follow-up with developers if build failure persists beyond one night
 * Monitor fsdev mailing list for platform specific or CVS related build issues
 * Monitor CVS check-in emails for new features and bug fixes, particularly stable branch check-ins, which should be documented in the ReleaseNotes page
 * Monitor freesurfer and martinos-tech mailing lists for freesurfer OS related problems (requiring knowledge of the differences in Linux's, and Mac, and video driver issues)
 * Monitor email results of the bi-nightly automatic testing of recon-all on bert (ie, check that i686, x86_64 and powerpc test platforms have successful tests, and that they are still running).
 * Monitor bugzilla for stale issues and periodically ping developers

==== Sporadic ====
 * Build and Release:
  * When it is necessary to release a new stable version, follow the steps in the ReleasePlan 
  * When a new release occurs, build freesurfer on the unsupported platforms: 
   * the 32bit and 64bit Debian machines at MIT (martian and martini)
   * the Itanium cluster machine at SDSC
   * the Sparc Solaris machine at BWH (although currently, freesurfer doesnt build on sparc)
  * Work with [[http://apsy.gse.uni-magdeburg.de/main/index.psp?sec=1&page=hanke/debian&lang=en|M. Hanke]] to make sure freesurfer builds under Debian as a Debian package (for redistribution when open-sourced)
  * Build freesurfer on new platforms
  * Resolve seychelles problems relating to freesurfer
  * When 3rd-party packages are updated, namely VTK and KWWidgets (which are CVS check-outs, thus subject to periodic bug fixes), then update package on all supported platforms (/usr/pubsw/packages), ensuring that a single source builds on all supported and the select unsupported platforms.  Keep the DevelopersGuide up-to-date in this regard.
 * Test:
  * If an automatic test fails, analyze the output logs to determine and 'grade' the failure: is it a simple failure, explainable by a known recent code change having neglible impact on results? or is this a real problem, like cortical thick is suddenly 10% different for unknown reasons?
  * Maintain the aseg and aparc atlases: know how to build and test a new atlas

==== New ====
 * Build and Release:
  * Create VMWare Freesurfer virtual machine for Linux (so that freesurfer can run on Windows)
  * Buy and setup a 64bit Intel Mac Pro, and setup as a build and test machine
  * Create a Mac Universal binary for Freesurfer (which is compatible with both powerpc and intel) 
  * Setup a read-only CVS server, for open-source code distribution (use the virtual server that Paul setup, and create cronjob to copy nightly the real CVS to the read-only CVS, excluding non-public code)
  * Explore and mess with trying to get freesurfer to build in CMake, at least portions of it relating to Qdec 
 * Test:
  * Setup automatic tests of bert for the 'dev' enviro
  * Setup automatic tests of buckner40 for the 'stable' enviro
  * Expand tests to cover more binaries, particularly mri_glmfit, where a group analysis could be automatically run on the buckner40
  * Create a [[http://public.kitware.com/Dart/HTML/Index.shtml|Dart server]], with Dashboard, to receive nightly build and test results, for public web-page display


For LCN faculty/staff, this page is also (identically) documented here: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Release-Engineer.aspx
