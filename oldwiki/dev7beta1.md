= FreeSurfer Version 7 Release =
This page describes the version 7.0.0 release of FreeSurfer. Below are tarballs and RPMs that you can download and install.

[[https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseNotes|read_the_release_notes_here]]

== FreeSurfer Release 7 System Requirements ==
'''Summary of Requirements:'''<<BR>> Operating Systems: <<BR>> Linux - we use/test CentOS6, CentOS7, CentOS8, Ubuntu18<<BR>> MacOS - we use/test on macOS 10.12 - 10.15<<BR>> Processor Speed: 2.8GHz or higher<<BR>> RAM: 8GB for recon, 16GB suggested for viewing graphics<<BR>> Graphics card: 3D graphics card with its own graphics memory & accelerated OpenGL drivers<<BR>> Size of installed image: 10GB<<BR>> Typical size of a processed subject: 300MB<<BR>> Other requirements: Matlab (only needed to run FS-FAST, the fMRI analysis stream)

'''Linux install and setup:''' [[https://surfer.nmr.mgh.harvard.edu/fswiki//dev7beta1_linux|here]].

'''Mac install and setup:''' [[https://surfer.nmr.mgh.harvard.edu/fswiki//dev7beta1_mac|here]].

----
----
||'''OS''' ||'''Build Platform''' ||'''Version''' ||'''Release Date''' ||'''Download''' ||'''Size''' ||
||Linux ||CentOS 6 x86_64 (64b) tar archive   ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-linux-centos6_x86_64-7.0.0.tar.gz]] ||4.4G ||
||Linux ||CentOS 6 x86_64 (64b) RPM installer ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-CentOS6-7.0.0-1.x86_64.rpm]] ||3.7G ||
||Linux ||CentOS 7 x86_64 (64b) tar archive   ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-linux-centos7_x86_64-7.0.0.tar.gz]] ||4.4G ||
||Linux ||CentOS 7 x86_64 (64b) RPM installer ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-CentOS7-7.0.0-1.x86_64.rpm]] ||3.6G ||
||Linux ||CentOS 8 x86_64 (64b) tar archive   ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|use the CentOS7 tar archive]] ||4.4G ||
||Linux ||CentOS 8 x86_64 (64b) RPM installer ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|use the CentOS7 rpm]] ||3.6G ||
||MacOS ||MacOS X (64b Intel) tar archive     ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-darwin-macOS-7.0.0.tar.gz]] ||4.1G ||
||MacOS ||MacOS X (64b Intel) PKG installer   ||7.0.0 release ||Apr 2020 ||[[https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.0.0-beta/TBD|freesurfer-darwin-macOS-7.0.0.pkg]] ||4.1G ||

'''''Important Note:''' When processing a group of subjects for your study, it is essential to process all your subjects with the same version of !FreeSurfer, on the same OS platform and vendor, and for safety, even the same  version of the OS.  While we continue to work to ensure that results  match across platforms, there are none-the-less system-level libraries  that are OS dependent.  An exception to this rule is that you may view  and edit files across any platform or version, and run some  post-processing tools (outside the recon-all stream) if you check with  us first (for instance you may run the longitudinal processing with  newer versions).''
