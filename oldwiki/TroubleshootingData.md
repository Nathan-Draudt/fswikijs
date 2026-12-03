 *To follow this exercise exactly be sure you've downloaded the [https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Data tutorial data set] before you begin. This set of exercises is not possible without the [https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Data tutorial data set].

= Troubleshooting your output =

This set of exercise will take you through a few examples of problem outputs, asking you to identify the problems and possible methods to fix the problems.  Each example will have a before and after picture, as well as an explanation of how to fix the problems seen.

Below is a list of common things that require manual intervention.  There is a link to a page describing how and when to use each of these edits.  You can either read those now, or as needed while you go through this Troubleshooting exercise.

 *[wiki:Self:FsTutorial/SkullStripTutorial Skull strip]
 *[wiki:Self:FsTutorial/ControlPoints Adding control points]
 *[wiki:Self:FsTutorial/FixingGeomInaccuracies Edits to the wm volume]
 *[wiki:Self:FsTutorial/PialEdits Edits to the brainmask volume]

== Subject 1 ==

First make sure you have your SUBJECTS_DIR set to the correct location:
{{{
setenv SUBJECTS_DIR $FREESURFER_HOME/subjects/buckner_data/tutorial_subjs
}}}

Now you can open the first subject, subject1_before, in tkmedit.
{{{
tkmedit subject1_before brainmask.mgz lh.white -aux T1.mgz -aux-surface rh.white
}}}
This will open the brainmask.mgz volume, the T1.mgz loaded as aux, and the surfaces for both hemispheres.

Open a second terminal window and open the surfaces in tksurfer:
{{{
setenv SUBJECTS_DIR $FREESURFER_HOME/subjects/buckner_data/tutorial_subjs
tksurfer subject1_before lh inflated &
tksurfer subject1_before rh inflated &
}}}
This will open the inflated surfaces for both hemisphere in tksurfer.

You can feel free to open other volumes in aux or to load in the aseg.mgz if you want or need to.  Take a look at this first subject, inspecting the various outputs that were mentioned in the [wiki:Self:FsTutorial/OutputData previous exercise] and see if you can indentify what is wrong.

If you are stuck and you need a [wiki:Self:FsTutorial/TroubleshootingHints hint] you can click for some help.

When you think you've identified the problem, click [wiki:Self:FsTutorial/SkullStripFix here] for detailed instructions on how you can fix it.

== Subject 2 ==
Now, take a look at the next subject, subject2_before.
{{{
tkmedit subject2_before brainmask.mgz lh.white -aux T1.mgz -aux-surface rh.white
}}}
Again, this will bring up the brainmask.mgz volume and the T1.mgz volume and the surfaces for both hemispheres.

In your second terminal window, if not already open, open the surfaces in tksurfer:
{{{
setenv SUBJECTS_DIR $FREESURFER_HOME/subjects/buckner_data/tutorial_subjs
tksurfer subject2_before lh inflated &
tksurfer subject2_before rh inflated &
}}}
This will open the inflated surfaces for both hemispheres in tksurfer.

You may need to open other volumes in order to see or fix the problem.  Take a look through this subject and see if you can identify what is wrong.

If you are stuck and you need a [wiki:Self:FsTutorial/TroubleshootingHints hint] you can click for some help.

When you think you've identified the problem, click [wiki:Self:FsTutorial/WhiteMatterEdits here] for detailed instructions on how you can fix it.

== Subject 3 ==
