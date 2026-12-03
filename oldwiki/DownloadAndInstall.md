## page was renamed from QuickInstall

= FreeSurfer Download and Install =


=== The Current Version 8 Release is 8.2.0 (March 2026) ===

=== The Last Version 7 Release is 7.4.1 (June 2023) ===

Public links to the current release packages and instructions are on the release downloads page [[rel7downloads|7.X_releases]].  Please note that Linux RPM/DEB and MacOS installer packages are available (in lieu of tar archives starting with the 8.0 release).

If you have not yet upgraded to the most recent version of Freesurfer, you can read about the differences among the various versions in the ReleaseNotes, [[https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseNotes|read_the_release_notes_here]].

Martinos users should visit InternalFreeSurferDistributions for instructions on how to use pre-installed !FreeSurfer distributions.

Instructions are available [[https://drive.google.com/file/d/1uNwv29fCeuMHrmTyXw94ZSuroNsPOxu-/view?usp=sharing|here]] about how to setup the 7.4.1 release in a virtual machine (VM) guest OS (Ubuntu 22) hosted by the open source application [[https://www.virtualbox.org/|Virtual Box]] from Oracle systems.  The Virtual Box application runs on most any Windows, Mac and Linux machine equipped with an Intel processor.  As of this writing, Virtual box does not work on arn64 based machines such as the silicon macs with M1, M2, M3 processors.  For a Windows only VM setup, see the instructions [[https://surfer.nmr.mgh.harvard.edu/fswiki/FS7_wsl_ubuntu|here]] about how to install and run Freesurfer on the Windows Subsystem for Linux.  Please note WSL2 requires an additional install of a 3rd party X-server on the Windows host in order to view images in applications such as Freeview (not necessary when running Virtual Box).<<BR>>

=== The Last Version 6 Release (Jan 2017) ===

Freesurfer v6 release downloads and installation instructions are [[rel6downloads|here]].

'''''Important Note:''' When processing a group of subjects for your study, it is essential to process all your subjects with the same version of !FreeSurfer, on the same OS platform and vendor, and for safety, even the same  version of the OS.  While we continue to work to ensure that results  match across platforms, there are none-the-less system-level libraries  that are OS dependent.  An exception to this rule is that you may view  and edit files across any platform or version, and run some  post-processing tools (outside the recon-all stream) if you check with  us first (for instance you may run the longitudinal processing with  newer versions).''

=== Other Versions ===

'''Development Version:''' Daily builds of the !FreeSurfer development branch can be downloaded from [[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/dev|here]]. 

'''Older Releases:''' Previous releases of !FreeSurfer can be downloaded from [[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer|here]].

'''Freeview:''' For instructions on how to update Freeview, !FreeSurfer's visualization app, visit the following page: [[UpdateFreeview|Updating Freeview]].

== License ==
A license key must be obtained to make the !FreeSurfer tools operational. Obtaining a license is free and comes in the form of a license.txt file. Once you obtain the license.txt key file, copy it to your !FreeSurfer installation directory. This is also the location defined by the '''{{{FREESURFER_HOME}}}''' environment variable. 

[[https://surfer.nmr.mgh.harvard.edu/registration.html|Follow this link to obtain a license key.]] 

== Additional Resources ==

[[https://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials|Try our tutorials]]

[[https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription|Sign up for a FreeSurfer course]]

[[https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferSupport|Join the FreeSurfer support forum, ask a question, or view the archives]]

{{attachment:openneuro_badge.svg}}  A free and open platform that can be used to run !FreeSurfer. For more information, [[https://surfer.nmr.mgh.harvard.edu/fswiki/OpenNeuro|click here]].
