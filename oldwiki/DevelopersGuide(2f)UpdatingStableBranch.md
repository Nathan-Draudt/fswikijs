= Updating the Stable branch =

The CVS repository for FreeSurfer has a stable branch. This is a path
of code that we will maintain and compile for use as "FreeSurfer beta"
that will not receive any new features, only bug fixes. If a bug is
found in the stable version, the bug fixes will have to be done on the
stable branch of code, and then merged into the main branch.

You should have two complete copies of the code repository, one for
the main branch or trunk, and one for the stable branch. I suggest you
create an fsdev/ directory and put two subdirectories in it, stable/
and trunk/. In fsdev/trunk, do a

{{{
cvs checkout dev
}}}

to get the main trunk of code. In fsdev/stable, do a 

{{{
cvs checkout -r stable2 dev
}}}

If 'stable2' is the name of the branch. (As of Jan 05, the most
current stable branch is 'stable2', but the next one will be
'stable3', etc.) This will create a sticky copy of the stable
branch. All changes made with 'cvs commit' and accesses made with 'cvs
update' in fsdev/stable will apply to the stable branch, not the
trunk.

When a developer needs to make edits to the stable branch to fix a
bug, cd into fsdev/stable/dev and do a 'cvs update' to make sure you
have the most current copy of the stable branch. Then make your edit
as you normally would and 'cvs commit' it.

Now the bug fix exists in the stable branch, but not the main
trunk. You can use CVS's merging functionality to merge the changes
from the stable branch to the trunk. This must be done on a
file-by-file basis. (*)

The files in the stable branch have their own revision history; there
may be several revisions in the stable branch of a single
file. However, we want to only merge the changes in the last revision
to the file in the main trunk. Without specifying which revision to
use, CVS will try to merge the changes in all revisions, which could
be bad. So what we'll do is tag the file in the stable branch every
time it's merged into the main trunk. (Note that the first time you
update from a file in the stable branch, it will not have this tag.)
We'll call that tag 'merged-from-stable2', and every time we merge,
we'll tell CVS to merge all the changes from the 'merged-from-stable2'
tag to the most current revision into the file in the main trunk.

Say you edited mri.c in the stable branch. cd to
fsdev/trunk/dev/utils. The command 

{{{
cvs update -kk -j merged-from-stable2 -j stable2 mri.c
}}}

will merge the changes in the stable version of mri.c with the tag
'merged-from-stable2' to the trunk version of mri.c. The -kk option
prevents CVS keywords in the file (such as the Id keyword) from
causing conflicts. The first -j tells us to start merging with the
revision specified, 'merged-from-stable2', and the second -j tells us
to merge up to the end of the 'stable2' branch.

If this is the first time you're merging in this branch, you'll get an
error message saying that the tag 'merged-from-stable2' doesn't
exist. If this is the case, use the 'pre-stable2-branch' tag, which
was created before the stable2 merge:

{{{
cvs update -kk -j pre-stable2-branch -j stable2 mri.c
}}}

Note that you may get a conflict message, in which case you should
resolve them by editing the file. Once the merge is successful, 'cvs
commit' it to make the change in the main trunk.

With a successful merge, we need to tag the file in the stable branch
with the 'merged-from-stable2' tag. So go back to fsdev/stable/dev and
tag that file with the command:

{{{
cvs tag -F merged-from-stable2 mri.c
}}}

Note that again you should specify the file name. Normally CVS will
not tag a file with a tag name if that tag name already exists in the
file. Since we basically want to create a moving tag, we want CVS to
delete the original tag location and move it to the current
revision. The -F option does this.

In summary, to edit a file (in this example, mri.c) in the stable
branch and merge the change to the main trunk:

 1. {{{cd fsdev/stable/dev}}}

 Move to stable branch.

 1. {{{cvs update}}}

 Update stable branch.

 1. Edit {{{mri.c}}} to make the change, build, and install into freesurfer_beta

 1. {{{cvs commit utils/mri.c}}}

 Commit change to stable branch.

 1. {{{cd fsdev/trunk/dev}}}

 Move to main trunk (dev).

 1. {{{cvs update -kk -j merged-from-stable2 -j stable2 utils/mri.c}}}

 Merge changes from stable into main. If you get an error message about the tag not exists, do:

 {{{cvs update -kk -j pre-stable2-branch -j stable2 utils/mri.c}}}

 1. Resolve conflicts in {{{utils/mri.c}}}, and test the build.

 1. {{{cvs commit utils/mri.c}}}

 Commit change to main trunk.

 1. {{{cd fsdev/stable/dev}}}

 Move to stable branch.

 1. {{{cvs tag -F merged-from-stable2 utils/mri.c}}}

 Rag the file in the stable branch.

 (*) Not technically, but in our repository we have binary and text files. Keywords are turned off for binary files, since we don't want binary data that happens to match keywords expanded by CVS, as this would change the binary unpredictably. Using the -kk option works for text files, but using it with binary files clears the flag that tells cvs not to use keyword expansion on the file. So, I suggest merging on a file-by-file basis and avoid batch merges to avoid accidentally using the -kk flag with a binary file and clearing the binary flag.
