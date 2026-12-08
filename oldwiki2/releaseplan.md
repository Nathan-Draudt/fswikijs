#acl LcnGroup:read,write,delete,revert All:

#  FreeSurfer Release Plan 
This page describes the steps followed by the Release Engineer to release a new public stable release of !FreeSurfer.

 * Tag the separation point {{{cvs c}}}
 * Create the branch {{{cvs tag -r stable6_0 -b stable6}}}
 * Or in git, tag the separation point {{{git tag stable6_0}}}
 * Create the branch {{{git checkout -b stable6}}}

 * Edit /space/freesurfer/scripts/build_release_type.csh to increment STABLE_VER_NUM and STABLE_PUB_VER_NUM vars.  Be sure to commit this updated build_release_type.csh script to the CVS dev/distribution directory.
 * Edit /space/freesurfer/scripts/build_release_type.csh to ensure all libraries (gt, vtk, itk, etc) are pointing to the proper location.
 * Ensure that the bi-nightly automatic tests running recon-all on bert using the stable enviro on each supported platform has passed its tests at least once (preferably twice) using the same code base as that which will be released.
 * Ensure that [[https://surfer.nmr.mgh.harvard.edu/fswiki/ReleaseTestPlanSignOff|sign off tests]] are run.
 * Ensure that all the GUI apps work (freeview, qdec, tkmedit, tksurfer and tkregister).
 * Ensure that the ReleaseNotes page is up-to-date with all known issues.
 * Trigger the build of stable-pub by placing a file called PUB in /space/freesurfer/build/<machine_name>. This can be done by calling the /space/freesurfer/build/scripts/set_build_stable-pub_flags.csh script. The resulting tarball will be placed in /space/freesurfer/build/pub-releases. This is the release candidate.

 * '''OPTIONAL''' Extract the resulting tarball into /usr/local/freesurfer, run bert with this version, and then retar. This is so the bert included in the release is run with the actually released version.

{{{
## Extract the release candidate
$> cd /space/freesurfer/build/pub-releases
$> tar -C /usr/local/freesurfer -xzvf freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0-2beb96c.tar.gz

## Rename the extracted folder as release version number.
$> cd /usr/local/freesurfer
$> mv freesurfer stable6_0_0
$> cp /space/freesurfer/.license stable6_0_0

## Run bert with the release candidate
$> export FREESURFER_HOME=/usr/local/freesurfer/freesurfer
$> source $FREESURFER_HOME/SetUpFreeSurfer.sh
$> recon-all -s bert -all

## Although it is very much to be avoided, this the point 
## where you would make any additional alterations to the release 

## Finally, retar the freesurfer directory with the bert subject. 
## Give it the same same as the contents of the build-stamp.txt file
## minus the hash. (i.e. freesurfer-Linux-centos6_x86_64-stable-pub-v6.0.0.tar.gz)
$> cd /space/freesurfer/build/scripts
$> ./create_targz.csh centos6_x86_64 stable6_0_0
$>
}}}
 * Untar this file on a laptop and test one last time.
 * Copy to /space/freesurfer/build/pub-releases/v?.?.? and upload to the /cluster/pubftp/dist/?.?.? directory.
 * Update the [[Download]] page with the names and sizes of the tarballs
 * (?) Upload the files md5sum.txt and sha1sum.txt (found in the directory /space/freesurfer/build/pub-releases, created by the postprocess_targz.csh script).
 * Click on the links on the [[Download]] page to make sure that the links work (that they begin downloading).
 * Again, make sure the ReleaseNotes page is up-to-date, and the main page (where it states the number of the current release).
 * Optionally post a message to the freesurfer list.
 * Optionally update the [[http://www.nitrc.org/news/?group_id=62|NITRC freesurfer webpage]].
