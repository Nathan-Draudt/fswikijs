To make a local copy of an old Freesurfer distribution, you'll need about 3G of storage space. For this example, we'll use the old {{{freesurfer_alpha}}}. This also applies to the old {{{freesurfer_beta}}} (/space/lyon/1/home/freesurfer_beta) and {{{freesurfer_dev}}}, but '''not''' the {{{/usr/local/freesurfer}}} versions, such as FreeSurferStable and FreeSurferDev. For information on making local copies of those versions, see MakingPrivateCopiesOfDistributions.

First copy the {{{freesurfer_alpha}}} directory to where you're going to store it locally:

{{{
cp -r ~inverse/freesurfer_alpha yourdirectory/freesurfer}}}

From now on, I'll use {{{freesurfer/}}} and {{{/path/to/yourdirectory/freesurfer/}}}
to refer to the directory you just created locally.

Modify the file {{{freesurfer/nmr-std-env}}} to use your new version:

1) Remove the line near the top that starts:
{{{
echo "`date`|`whoami`|nmr-std-env" >> ...}}}

2) Replace the references to {{{~inverse/freesurfer_alpha}}} to the new location of {{{freesurfer/}}}, i.e. {{{yourdirectory/freesurfer}}}. These references are:

{{{line 42: setenv FREESURFER_HOME ~inverse/freesurfer_alpha
line 47: setenv FSFAST_HOME     ~inverse/freesurfer_alpha/fsfast}}}

They should become:

{{{line 42: setenv FREESURFER_HOME /path/to/yourdirectory/freesufer
line 47: setenv FSFAST_HOME     /path/to/yourdirectory/freesurfer/fsfast}}}

3) Replace the reference to the inverse subjects directory with one to your own default subjects directory:

{{{
line 44: setenv SUBJECTS_DIR    /space/sake/3/users/inverse/subjects}}}

This should become:

{{{
line 44: setenv SUBJECTS_DIR    /path/to/your/subjects}}}

Then you just:

{{{
source /path/to/yourdirectory/freesurfer/nmr-std-env}}}

to use your local copy.
