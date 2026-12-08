For a stable, supported distribution users are stroungly encouraged to use FreeSurferStable. If FreeSurferStable does not suit your needs, you can create a private distribution following the instructions here. Please note that the FreeSurferSupport team will ''not'' acknowledge technical support requests for private distributions.

To make a local copy of an old Freesurfer distribution, you'll need about 3G of storage space. For this example, we'll use the FreeSurferStable. This also applies to the old FreeSurferDev, but not the old {{{freesurfer_alpha}}}, {{{freesurfer_beta}}}, and {{{freesurfer_dev}}} versions. For information on making local copies of those versions, see MakingPrivateCopiesOfObsoleteDistributions.

First determine if the machine you are currently using is a 32bit or 64bit machine.  This is important only if you will be using the seychelles cluster nodes.  The cluster nodes are a mix of 32bit and 64bit nodes, and a 64bit build of freesurfer will not run on the 32bit nodes (however, a 32bit build of freesurfer will run on both 32bit and 64bit nodes).  To determine your machine type, type:
{{{
uname -m
}}}
If it outputs {{{x86_64}}}, then you have a 64bit machine.  It is fine to make a frozen version of freesurfer on this machine, but you must take special care to use only the 64bit cluster nodes.  If it outputs {{{i686}}}, you have a 32bit machine, and your frozen version will run on all cluster nodes.

Now, to create your frozen version, copy the {{{FREESURFER_HOME}}} directory to where you're going to store it locally:

{{{
cp -Lr /usr/local/freesurfer/stable /path/to/yourdirectory/freesurfer
}}}

'''Note!''' on the Mac, use {{{cp -LR}}}, where the R is capitalized.

In the cp command, the -L flag forces the copy of contents of symlinks (such as the MNI and TCL libraries found in the lib directory).  If you want to copy of the FreeSurferDev distribution, replace the word {{{stable}}} with {{{dev}}} in the copy command.

From now on, {{{freesurfer/}}} and {{{/path/to/yourdirectory/freesurfer/}}}
will be used to refer to the directory you just created locally.

Note: in your copy, you can delete this directory:
{{{
rm -Rf /path/to/yourdirectory/freesurfer/bin-old
}}}

The {{{bin-old}}} directory is an artifact of the nightly build process (a spare copy in case of failure), but you will not need that bin-old directory, and it will save you about 1-2GB of space.

Next, modify the file {{{freesurfer/SetUpFreeSurfer.csh}}} to use your new version. Find the line that looks like this:

{{{
# Set this to the location of the freesurfer installation.
if (! $?FREESURFER_HOME) then
    setenv FREESURFER_HOME /usr/local/freesurfer/stable3
endif
}}}

You will need to comment out the if/endif statement and change the path to /path/to/yourdirectory/freesurfer.  It should look like this:

{{{
# Set this to the location of the freesurfer installation.
#if (! $?FREESURFER_HOME) then
    setenv FREESURFER_HOME /path/to/yourdirectory/freesurfer
#endif
}}}

You can also modify the SUBJECTS_DIR environment variable to point at your subject set associated with this study.

Then you just:

{{{
source /path/to/yourdirectory/freesurfer/SetUpFreeSurfer.csh}}}

to use your local copy.  To verify that you've done it correctly you should then run:

{{{
which recon-all
}}}

and it should return:

{{{
/path/to/yourdirectory/freesurfer/bin/recon-all
}}}

If this doesn't work, you should be sure there is nothing in your .cshrc or .login files that is preventing you from sourcing a new version.<<BR>>

'''Note''' The directory {{{bin-old}}} can be deleted from your frozen copy.  These exist as part of the nightly build backup procedure, and are not necessary to keep.
