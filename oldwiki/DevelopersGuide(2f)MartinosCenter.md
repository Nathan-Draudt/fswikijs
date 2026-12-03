#pragma section-numbers on
#acl LcnGroup:read,write,delete,revert All:
''INFO: This page contains old information and is saved for historical purposes.''

This page is targeted at MGH developers.

<<TableOfContents>>

== Making changes live ==
The current setup allows you to have your own private installation of FreeSurfer using {{{configure --prefix=/your/private/directory}}}. This lets you use {{{make install}}} to easily install the entire FreeSurfer environment into a local copy.

The purpose of having your own private installation of FreeSurfer is to use it as a testbed to make sure that (1) your updates, whatever they be, work in a freesurfer/ setup that is just like a real one, and (2) your updates are properly installed using 'make install'. Once you are sure of these two things, check in your updated files, including any configure.in and Makefile.am changes, etc, and the nightly build script will take care of the rest.

The nightly build stuff automatically updates and installs the dev/ distribution on all the build platforms (centos4, centos4-x86_64 and mac os). The next morning, just check if your changes are in any /usr/local/freesurfer/dev; if not, email fsdev. If they are in one /usr/local/freesurfer, they will be in the rest of them. (If any build/installs fail, fsdev group is notified, and will do the build/install manually for that day.)

Things not to do:

- Don't test your local setup by manually copying files into your local freesurfer/. Otherwise you can't be sure that the automated build will correctly install your files with 'make install'. The only way files should get into your freesurfer/ distro as with 'make install'.

- Don't try to install into /usr/local/freesurfer yourself (i.e. by setting your .configure --prefix=... to target it). It's set up so the build scripts can do their job automatically. Also, you would only be installing on one of the platforms. It's a pain to do all three builds on all build machines and verify it all worked - that's what the nightly build script is for, so let it do it for you.

If you absolutely need a 'hot fix' right away, and need to make changes live in any of the /usr/local/freesurfers before the nightly build stuff goes, email fsdev and somebody will do it.

== Notifications about binaries being committed ==

When someone commits new code email messages gets sent to a small group of individuals to document and approve the changes.


To add someone to this list:
{{{
mkdir tmp
cd tmp
cvs checkout CVSROOT
pico login (add names)
cvs commit loginfo
}}}
== How the nightly build works ==
First a note on the directory structure. At the NMR Center, in {{{/space/freesurfer/build}}} there is a directory for each build machine. Each builds a platform in {{{/space/freesurfer}}}, i.e. {{{/space/freesurfer/centos4.0}}}. Currently these are as follows:
|| '''Build machine''' || '''Platform''' || '''gcc''' || '''Processor''' || '''Dev nightly build time''' || '''Stable nightly build time''' ||
|| minerva || Linux-centos4.7_x86_64 || v3.4.6 || x86_64 dual opteron 2.7GHz, 8GB || 7:00PM  || 12:00AM ||
|| terrier || Linux-centos6.3_x86_64 || v4.4.6 || x86_64 quad xeon 3.3GHz, 24GB   || 9:00PM  || 2:00AM  ||
|| gust || Darwin-lion11.4.2 || v4.2.1 || Intel Core i7 (x86_64) 2.0GHz, 8GB      || 11:00PM || 4:00AM  ||
|| sleet || Darwin-snowleopard10.8.0 || v4.0.1 || Intel Core Duo (i386) 1.83, 2GB || 1:00AM  || 6:00AM  ||


Inside each {{{/space/freesurfer/build/MACHINE}}} is {{{trunk/}}} and {{{stable/}}}. The file {{{configure_options.txt}}} contains command-line arguments for {{{configure}}} for that platform, and {{{source_before_building.csh}}} (optional) contains environment variables that must be set (mainly things like CPPFLAGS that are used by configure but can't be passed in to configure via the command line from a cronjob). The trunk and stable directories contain cvs checkouts (use -P flag, ie 'cvs checkout -P', to purge deleted cvs directories).

To create a new build machine, just use an existing platform as a model.  You will need to: 1) cp -r /space/freesurfer/build/minerva /space/freesurfer/build/MACHINE, where MACHINE is the name of the new build machine. 2) in /space/freesurfer/build/MACHINE, change the various file contents and links to the appropriate platform 3) make sure there is a /space/freesurfer/PLATFORM directory for this new platform.

In {{{/space/freesurfer/build/scripts}}} is {{{build_dev.csh}}} and {{{build_stablepub.csh}}}. Each build machine runs {{{build_dev.csh}}} and {{{build_stablepub.csh}}} nightly, via a cron job (type 'crontab -e' to see the table). It basically goes to {{{/space/freesurfer/build/MACHINE/trunk/dev}}} and  {{{/space/freesurfer/build/MACHINE/stable/dev}}} does the following:

{{{
make distclean
cvs update -d
rm -rf autom4te.cache
aclocal
autoconf
automake
setenv FREESURFER_HOME /usr/local/freesurfer/dev
./configure `cat ${BUILD_DIR}/configure_options.txt` \
  --prefix=$FREESURFER_HOME \
  --bindir=$FREESURFER_HOME/bin-new
make clean
make
make check
make install
rm -rf $FREESURFER_HOME/bin_old
mv $FREESURFER_HOME/bin $FREESURFER_HOME/bin_old
mv $FREESURFER_HOME/bin-new $FREESURFER_HOME/bin
}}}
A few things to note about this script.  The prior /bin dir is saved to /bin-old.  This is for two reasons: 1) for processes running against this nightly build, this prevents those binaries from core-dumping; 2) for builds that create a binary that core-dumps (due to some bug that was just introduced), the prior nights binary can be recovered and copied to /bin, until the bug is fixed.  The second thing to note is that the binaries are built into /bin-new, and only after make install is complete (which installs the binaries into /bin-new), is /bin-new moved to /bin.  This is, again, to accommodate recon-all scripts running overnight (running against the nightly build environment), so that a binary does not appear 'missing' during the switchover time to the new binaries.

The 'make check' command runs any unit tests that exist.  In a directories Makefile.am, refer to the targets check_PROGRAMS and TESTS.  If a test fails, the build script exits.  The tests should be simple and quick (unlike the automated testing scheme, which runs the entire recon-all script, described later).

The {{{build_stablepub.csh}}} works in {{{/space/freesurfer/build/MACHINE/stable/dev}}} and also does:

{{{
make release prefix=/usr/local/freesurfer/stable-pub
}}}
All the autotools stuff guarantees that enough of the Makefiles will be regenerated to ensure that new directories will be added to all Makefiles. This wouldn't normally be done with a simple {{{./config.status}}} because {{{configure}}} may need to be regenerated to know about new directories.

Note that all machines can run these scripts at any time from the command line. This lets maintainers (NickSchmansky, KrishSubramaniam) explicity do a build and install on any machine if a 'hot fix' is needed.

Additionally, a developer can go to each machine's {{{/space/freesurfer/build/MACHINE/trunk/dev}}}, update code, and do a {{{make install}}} from an individual binary directory if a hot fix is needed for a single binary before the nightly build. This is the quick and dirty way of doing an update for a single binary without waiting for the nightly build. For example, to update tkmedit, the developer would, for each build machine:

{{{
cd /space/freesurfer/build/MACHINE/trunk/dev/tkmedit
cvs update
make install
}}}
This would install the files to {{{/usr/local/freesurfer/dev}}}. However, the developer must know about file dependencies. In this case, the script files that tkmedit may also need to be updated, so the developer would also have to {{{cvs update}}} and {{{make install}}} from {{{dev/scripts}}}.

== How the daily testing works ==
'''Note: work-in-progress!'''

The long-term goal is to run a suite of tests on each platform to ensure that Freesurfer is consistently producing the same results within a tolerance.  This ideal is difficult to achieve, given the wide variety of process streams that exist.  However, the basic testing involves running recon-all on one or more reference subjects, and checking that the results (volume and surface files, and stats) are identical to past results (the reference).

The test platforms are:
|| '''Test machine''' ||'''Build''' || '''Platform''' || '''Processor''' || '''Mon''' || '''Tues''' || '''Wed''' || '''Thurs''' || '''Fri''' || '''Sat''' || '''Sun''' ||
|| tensor opteron ||centos4-stable5|| Linux-centos5 || x86_64 Opteron, 4GB ||noon || || || noon ||  || || ||
|| tensor opteron ||centos4_x86_64-stable5|| Linux-centos5_x86_64 || x86_64 Opteron, 4GB || || noon || || || noon || || ||
|| tensor opteron ||dev|| Linux-centos5_x86_64 || x86_64 Opteron, 4GB || || || noon || || || noon || ||

The script {{{space/freesurfer/subjects/test/weekly_test/scripts/test_recon-all.csh}}} runs the testing on a platform.  Basically, it will:

{{{
 source /usr/local/freesurfer/stable/SetUpFreeSurfer.csh
 recon-all -i <reference_src_mri_orig_files> -s <test_subject> -all
 mri_diff <reference_volumes> <test_subject_volumes>
 mris_diff <reference_surfaces> <test_subject_surfaces>
 diff <reference_stats_files> <test_subject_stats_files>
}}}

Note that nodes on the 'tensor' cluster are used.  The crontab running as 'nicks' on tensor looks like this:
{{{
PATH=/bin:/usr/bin:/usr/local/bin
SFTS=/space/freesurfer/subjects/test/weekly_test/scripts
SFTSRC=/space/freesurfer/subjects/test/weekly_test/runcopy
SFTRSD=/space/freesurfer/subjects/test/weekly_test/subjects
SFTTSD=/test/space/freesurfer/subjects/test/weekly_test/tsd

# test 64-bit stable build (opteron)
0 12  * * 2 cp $SFTS/test_recon-all.csh $SFTSRC/x86_64/ >/dev/null 2>&1
1 12  * * 2 pbsubmit -l nodes=1:opteron -c "$SFTSRC/x86_64/test_recon-all.csh -tsd $SFTTSD/x86_64 -fshome /space/freesurfer/centos4.0_x86_64/stable"
0 12  * * 5 cp $SFTS/test_recon-all.csh $SFTSRC/x86_64/
1 12  * * 5 pbsubmit -l nodes=1:opteron -m nicks -c "$SFTSRC/x86_64/test_recon-all.csh -tsd $SFTTSD/x86_64 -fshome /space/freesurfer/centos4.0_x86_64/stable"

# test 32-bit stable build (on 64b)
0 12  * * 1 cp $SFTS/test_recon-all.csh $SFTSRC/i686/ >/dev/null 2>&1
1 12  * * 1 pbsubmit -m nicks -c "$SFTSRC/i686/test_recon-all.csh -tsd $SFTTSD/i686 -fshome /space/freesurfer/centos4.0/stable"
0 12  * * 4 cp $SFTS/test_recon-all.csh $SFTSRC/i686/
1 12  * * 4 pbsubmit -m nicks -c "$SFTSRC/i686/test_recon-all.csh -tsd $SFTTSD/i686 -fshome /space/freesurfer/centos4.0/stable"

# test 64-bit dev build (opteron)
0 12  * * 3 cp $SFTS/test_recon-all.csh $SFTSRC/x86_64/ >/dev/null 2>&1
1 12  * * 3 pbsubmit -l nodes=1:opteron -m nicks -c "$SFTSRC/x86_64/test_recon-all.csh -rsd $SFTRSD/dev/x86_64 -rs ernie -tsd $SFTTSD/dev/x86_64 -ts ernie -fshome /space/freesurfer/centos4.0_x86_64/dev"
0 12  * * 6 cp $SFTS/test_recon-all.csh $SFTSRC/x86_64/ >/dev/null 2>&1
1 12  * * 6 pbsubmit -l nodes=1:opteron -m nicks -c "$SFTSRC/x86_64/test_recon-all.csh -rsd $SFTRSD/dev/x86_64 -rs ernie -tsd $SFTTSD/dev/x86_64 -ts ernie -fshome /space/freesurfer/centos4.0_x86_64/dev"
}}}

Note that it is using {{{/space/freesurfer/subjects/test/weekly_test/tsd}}} as the SUBJECTS_DIR, so that is where to go (and {{{/space/freesurfer/subjects/test/weekly_test/logs}}}) to debug failures.  Also note that the test of stable defaults to using subject 'bert', whereas the test of dev uses 'ernie'.

Results (eventually) will be posted to the [[http://fsvm.nmr.mgh.harvard.edu|Dart server]] running on fsvm.nmr.mgh.harvard.edu which will post a webpage of build/test results.

== Creating and updating the stable branch ==
This section covers how to manage the different branches of the FreeSurfer code and how to make in-house public releases.

The CVS repository for FreeSurfer has a stable branch. This is a path of code that we will maintain and compile for use as public distribution that will receive limited and tested new features, and bug fixes. If a bug is found in the stable version, the bug fixes will have to be done on the stable branch of code, and then incorporated into the 'dev' tree.

You should have two complete copies of the code repository, one for the 'dev' tree or trunk, and one for the stable branch. It is suggested that you create an {{{fsdev/}}} directory and put two subdirectories in it, {{{stable/}}} and {{{trunk/}}} . In {{{fsdev/trunk}}}, do:

{{{
cvs checkout -P dev
}}}
to get the main trunk of code (and purge prior cvs-removed files).

In {{{fsdev/stable}}}, do:

{{{
cvs checkout -P -r stable6 dev
}}}
This assumes that 'stable6' is the name of the branch. (As of Apr 2015, the most current stable branch is 'stable6', but the next one will be 'stable7', etc.).  This will create a sticky copy of the stable branch. All changes made with 'cvs commit' and accesses made with 'cvs update' in {{{fsdev/stable}}} will apply to the stable branch, not the trunk.

=== Bug fix procedure ===

When a developer needs to make edits to the stable branch to fix a bug, cd into {{{fsdev/stable/dev}}} and do a {{{cvs update}}} to make sure you have the most current copy of the stable branch. Then make your edit as you normally would and {{{cvs commit}}} it.

Now the bug fix exists in the stable branch, but not the main trunk. You could use CVS's merging functionality to merge the changes from the stable branch to the trunk. However, this is a complicated process, and you're never really assured that an automated merge truly fixes the bug in a different code base... only a human with C/C++ knowledge can do this.  So, the recommended procedure is to manually merge the fix, notably using the GUI tool 'meld' which shows differences line by line and allows each line to be pushed into the other file.  

=== Stable build ===

To build a version for the NMR Center, use the public build directories on one of the build machines. Note that you must do the build on all versions so each platform distribution is updated.  See the section on nightly builds for this information.

In {{{/space/freesurfer/build}}}, there are directories that represent each build. In each directory, there are two more directories: {{{stable}}} and {{{trunk}}}. These represent the build branches.

If you want to make a release of stable, ssh into each of the build machines, go to {{{space/freesurfer/build/$MACHINE/stable/dev}}}, then cvs update, make, and make install. The configuration files are already set up to install the software into the proper path in {{{/usr/local/freesurfer}}}. Note that you may need to {{{cvs update -d}}} to get new directories, then run the {{{./setup_configure}}} script found in the {{{/dev}}} directory (runs autoconf, automake, etc.).

A script exists to do this, so, for example, to make a stable release:

 1. ssh minerva
 1. type: /space/freesurfer/build/scripts/build_stable-pub.csh

And repeat for other build machines.

=== Create a new stable branch ===

Creation of a new stable branch is conducted when the 'dev' tree has accumulated enough changes (namely features) and/or has diverged enough from the stable release code branch that a new stable release build from a 'stable' state of dev make sense.  When this point is reached, which is historically spaced by 1 - 4 years, then we choose to increment our public release number, ie. v3, v4, v5 etc.  Then, within this new stable release, we tag incremental releases which have various bug fixes or features (developed and well-tested in dev).

To create a new stable branch, for instance to create a new 'v6' stable version, you merely run this:
{{{
cvs rtag -b stable6 dev
}}}
noting here the convention we've followed of giving our branch names 'stable3', 'stable4', 'stable5', etc.  Note also that it doesn't matter where this command is issued (you don't need to be within a 'dev' checkout, and if you are, you don't need to update it).  

Once this is issued, then you will need to update all the build scripts and build directories to use this new branch.  The easiest way to do this is just goto to the stable5 build directory and create a stable6 directory modelled after it, and update the build_release_type.csh script, etc.

Note also that 'stable6' is not the same as a 'tag'.  Namely, soon after the 'stable6' branch is created, and its fully tested and ready for public release, you'll want to give it a tag with the release number.  This is how you do that:
{{{
cvs rtag -r stable6 release_6_0_0 dev
}}}
Noting here the convention we use for tags of the stable branch, namely 'release_6_0_0' in this example.  We create these tags so that later, if a problem is found with the release, a developer can checkout the code used to build v6.0.0 and debug it.  For example, to later get release_6_0_0, you type:
{{{
cvs checkout -r release_6_0_0 stable6 dev
}}}

After creating this new stable branch, a maintainer (Zeke or Nick) should right away checkout this new stable6 branch and then edit the 'AC_INIT' string at the top of configure.in and change where it says 'dev5' to 'stable6', and then commit the configure.in file.

== Third-party packages ==
Run-time Freesurfer requires several third-party packages in order to work.  The packages are either libraries where the shared libs are accessed at run-time (such as VTK and KWWidgets), or applications which contain binaries and possibly shared-libs (such the MNI toolkit, and the FSL tools).  An earlier section of this DevelopersGuide, the Configuring section, names these packages and how to build them.  But whereas the audience for that section is both external and internal builders of the source code (anticipating the open-source release), this 'Third-party packages' section is aimed at internal developers (eg. the 'fsdev' group).

There are three main issues pertaining to the maintenance of these packages:

 * maintaining the source code base, from which we build a package for local and public distribution
 * creation of symlinks in /usr/local/freesurfer, to simplify inclusion of packages in a public distribution
 * setup of !FreeSurferEnv.csh and !FreeSurferEnv.sh files to search for a package in expected locations, and setup paths/etc appropriately

To allow for apps, libs or packages compiled for different platforms to appear in the same directory location, NMR Help has setup symlinks from /usr/pubsw to a platform specific location.  Here's a table of those symbolic links (with names of machines that can be used for building):
|| '''Platform''' || '''(machine)''' || '''/usr/pubsw -->''' ||
|| centos4_x86_64 || (minerva) || /space/lyon/9/pubsw/Linux2-2.3-x86_64/ ||
|| centos4 || (fishie) || /space/lyon/9/pubsw/Linux2-2.3-i386/ ||
|| leopard-i686 || (hima) || /space/lyon/9/pubsw/MacOS10.6-i686/ ||

All packages should be installed in the directory {{{/usr/pubsw/packages}}}.  For instance, the MNI toolkit is installed in {{{/usr/pubsw/packages/mni}}}.  But this is taken further to account for package versioning.  A particular version is installed underneath the package name directory.  For instance, v1.4 of the MNI toolkit (which doesnt have a monolithic version number, but we just assign the version of the MINC sub-package to what we call the MNI toolkit), is installed in {{{/usr/pubsw/packages/mni/1.4}}}.  Furthermore, to specify the most current package (or more specifically, the package that everyone should be using by default), there is a symlink called {{{current}}} pointing to the most current package.  For instance, in {{{/usr/pubsw/packages/mni/}}} there is a symlink from {{{current}}} to {{{1.4}}}.  This brings-up '''another important point:''' in user-level scripts, such as Freesurfer's !FreeSurferEnv.csh and .sh scripts, always reference the path {{{/usr/pubsw/packages/<name>/current}}}, where <name> is the package name.  This dereferencing has come in handy on many occasions.

Let's walk-through the setup of some existing packages, firstly Tcl/Tk/Tix/BLT and then the MNI toolkit.

The Tcl/Tk/Tix/BLT combo package is found in {{{/usr/pubsw/packages/tcltktixblt}}}.  In there, the directory 8.4.6 is the current version for this combo package.  (An aside: This combo package exists because it is difficult to get Tix and BLT to work together with Tcl and Tk, especially with versions of Tcl/Tk already installed on external system.  Experience has shown that version 8.4.6 of Tcl/Tk builds and works nicely with Tix v8.1.4 and BLT v2.4z, so these were bundled together into the 'tcltktixblt' package and included with the public distribution).  Because this package is BSD licensed, we must distribute the source with our distributions.  So, the convention taken with this sort of package here at the NMR Center is to have a /src directory at the same level as the /bin, /lib/ and whatever other directories get installed in a build.  Within that /src directory is a .tar.gz file.  Within that file is the source code, and a custom 'build_tcltktixblt.csh' script, which builds the source, doing whatever is necessary to make it build on all the supported platforms (centos4_x86_64, centos4, and leopard).  This setup is also true for the vxl package, and is suggested for all future open-sourced packages that are to be distributed with Freesurfer.

The MNI toolkit is found in {{{/usr/pubsw/packages/mni}}}.  In there, the directory {{{1.4}}} is the current version for this combo package.  What we call the MNI toolkit is our own combo package of MNI tools, each having various versions.  For lack of a better system (and because the MINC package is the guts of the toolkit), we assign our combo version the version of the MINC version, which is v1.4.  (Note: according to the source website, http://www.bic.mni.mcgill.ca/software/distribution/, a number of packages have newer versions, so sometime I need to gather-up all the current versions, and make a new release, but for now, there is no pressing need to do this).  The {{{/usr/pubsw/packages/mni/current}}} directory points to the {{{1.4}}} directory, indicating that is the current version to use.

In lieu of keeping these packages in CVS, they are instead stored on the main server, ''surfer'', at:

ftp://surfer.nmr.mgh.harvard.edu/pub/dist/fs_supportlibs/src

If an update needs to be made to this source code, get the .tar.gz file from that location (surfer), make the update (installing in the proper /usr/pubsw/packages directory, making an appropriate version directory and updating the {{{current}}} symlink), tarzip the source, copy to the proper /src directory on each platform, and copy back to ''surfer''.

Now on to the topic of symbolic links.  Experience has shown that to reduce or eliminate compatibility conflicts between some of the third-party packages, and Freesurfer, it's easiest to just include some of these packages (the binaries) directly in our public distribution.  These packages include (no big suprises here): Tcl/Tk/Tix/BLT, VTK, and MNI.

To satisfy these two constraints:

 * internal (NMR Center) users of the /usr/local/freesurfer installation should use these packages (and not whatever is installed natively in /usr/local or /usr/)
 * external (public) users of the public distribution should get these very same packages (so there no difference between what is used internally and externally)

the following symbolic links exist in the /usr/local/freesurfer directories:
|| /usr/local/freesurfer/dev/mni --> || /usr/pubsw/packages/mni/current ||
|| /usr/local/freesurfer/dev/fsl --> || /usr/pubsw/packages/fsl/current ||
|| /usr/local/freesurfer/dev/lib/tcltktixblt --> || /usr/pubsw/packages/tcltktixblt/current ||
|| /usr/local/freesurfer/dev/lib/vxl --> || /usr/pubsw/package/vxl/current ||

and similarly for /usr/local/freesurfer/stable.  So now when the script {{{/space/freesurfer/build/scripts/create_targz.csh}}} is run to create either a 'dev' or 'stablepub' tarball for public distribution, it just symlinks either the /dev or /stable-pub directory in /usr/local/freesurfer to freesurfer, and tar's the whole thing ''using the 'h' flag'' so that it grabs the symlinked directories (those aforementioned packages).  Voila!  instant all-encompassing package, minimal complaints, one-stop shopping.  Again, a key to this working is for Freesurfer's !FreeSurferEnv.csh and .sh scripts to always reference the path {{{/usr/pubsw/packages/<name>/current}}}, where <name> is the package name.  View those files to see how its done for the MNI, FSL, VXL and TcltktixBLT packages.  Note that in the first part of the file, it searches known locations (FREESURFER_HOME/mni, FREESURFER_HOME/lib/tcltktixblt, etc) and sets a env-var, then later does the setup.

Lastly (and not quite on topic), to include a sample subject in the main freesurfer distribution, the following symlink exists:
|| /usr/local/freesurfer/dev/subjects/bert --> || /space/freesurfer/subjects/bert ||

== Release Plan ==
See ReleasePlan page for steps in creating a stable release.
