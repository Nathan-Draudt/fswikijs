## page was renamed from FsTutorial/TroubleshootingData
[[FsTutorial|top]] | [[FsTutorial/OutputData|previous]] | [[FsTutorial/LongitudinalTutorial|next]]

= Troubleshooting your output =

This set of exercises will take you through a few examples of problem outputs, asking you to identify the problems and possible methods to fix the problems.  Each example will have a before and after picture, as well as an explanation of how to fix the problems seen.

'''<<TableOfContents>>'''

== Preparations ==
=== If You're at an Organized Course ===
If you are taking one of the formally organized courses, everything has been set up for you on the provided laptop. The only thing you will need to do is run the following commands in ''every'' '''new''' terminal window (aka shell) you open throughout this  tutorial. Copy and paste the commands below to get started:

{{{
setenv SUBJECTS_DIR $TUTORIAL_DATA/buckner_data/tutorial_subjs
cd $SUBJECTS_DIR
}}}
''To copy: Highlight the command in the box above, right click and select copy (or use keyboard shortcut Ctrl+c), then use the middle button of your mouse to click inside the terminal window (this will paste the command). Press enter to run the command.''

These two commands set the SUBJECTS_DIR variable to the directory where the data is stored and then navigates into this directory. You can now skip ahead to the tutorial (below the gray line).

=== If You're not at an Organized Course ===
If you are '''NOT''' taking one of the formally organized courses, then to follow this exercise exactly be sure you've downloaded the [[FsTutorial/Data|tutorial data set]] before you begin. If you choose not to download the data set you can follow these instructions on your own data, but you will have to substitute your own specific paths and subject names. These are the commands that you need to run before getting started:

{{{
tcsh
source your_freesurfer_dir/SetUpFreeSurfer.csh
setenv SUBJECTS_DIR $TUTORIAL_DATA/buckner_data/tutorial_subjs
cd $SUBJECTS_DIR
}}}
Notice the command to open tcsh.  If you are already running the tcsh command shell, then the 'tcsh' command is not necessary. If you are not using the tutorial data you should set your {{{SUBJECTS_DIR}}} to the directory in which the recon(s) of the subject(s) you will use for this tutorial are located.

--------
== Failure Modes ==
Below, we ask you to look at several subjects with various errors that require manual intervention. Open each subject and try to identify the problem on your own. For each subject, there is a link to instructions on how to fix the problem.  While you are trying to identify the problems with the subjects listed below you may find it helpful to refer back to the [[FsTutorial/OutputData|previous exercise]], or open your own instance of the subject good_output to compare these subjects to a good example.
----
=== Edits to the brainmask volume ===
Open the subject, '''pial_edits_before'''.  

{{{
tkmedit pial_edits_before brainmask.mgz -aux T1.mgz -surfs

}}}

The command above will open the brainmask.mgz volume, the T1.mgz loaded as aux, and the surfaces for both hemispheres. (You can feel free to open other volumes in aux or to load in the aseg.mgz if you want or need to.) Scroll through the slices of this subject to check the pial and white surfaces for accuracy, making sure they follow the actual gray/white boundaries and that they do not include anything that should not be included.


If you would like to see the inflated surfaces for each hemisphere of this subject, '''open a second and third terminal window''', then open the surfaces in tksurfer:

{{{
tksurfer pial_edits_before lh inflated 
}}}

{{{
tksurfer pial_edits_before rh inflated 
}}}

Once you have identified the problem (or have given up!), click [[FsTutorial/PialEdits|here]] for detailed instructions on how you can fix it.

----
=== Edits to the wm volume ===
Now, take a look at the next subject, '''wm1_edits_before'''.

{{{
tkmedit wm1_edits_before brainmask.mgz -aux T1.mgz -surfs

}}}

Again, this will bring up the brainmask.mgz volume, the T1.mgz volume, and the surfaces for both hemispheres.

In your second and third terminal window, if not already open, open the surfaces in tksurfer:

{{{
tksurfer wm1_edits_before lh inflated  
}}}


{{{
tksurfer wm1_edits_before rh inflated 
}}}

This will open the inflated surfaces for both hemispheres in tksurfer.

The trouble with this subject has occurred during the white matter segmentation step. Check the surfaces in the T1 volume to find the spot that does not match the actual gray/white boundary. If you load the wm.mgz volume as the aux volume you will see a hole in this area. If you are looking in tksurfer you will see a hole or dimple in the inflated surface. You can use the "save point" "goto point" commands to find this spot in the volume.
 
Click [[FsTutorial/WhiteMatterEdits|here]] for detailed instructions on how you can fix it.  You can also compare the original data to a corrected and rerun version, '''wm1_edits_after'''.  

To view this corrected subject (which was corrected by following the detailed instructions provided to you):

{{{
tkmedit wm1_edits_after brainmask.mgz -aux wm.mgz -surfs

}}}

----

=== Skull strip ===
Now, take a look at the next subject, '''skullstrip1_before''', in tkmedit.

{{{
tkmedit skullstrip1_before brainmask.mgz -aux T1.mgz -surfs
}}}

This will open the brainmask.mgz volume, the T1.mgz loaded as aux, and the surfaces for both hemispheres.

The trouble with this subject has occurred in the skull stripping step. Check the brainmask.mgz volume carefully, comparing it to the T1.mgz volume (loaded in aux) to make sure that the skull has been completely stripped away, leaving behind the complete cortex and the cerebellum.

You can feel free to open other volumes in aux or to load in the aseg.mgz if you want or need to.  

Click [[FsTutorial/SkullStripFix|here]] for detailed instructions on how you can fix it.  You can also compare this to the finished version, '''skullstrip1_after'''.

----
=== Adding control points ===
Now, take a look at the next subject, '''cp_before'''.

{{{
tkmedit cp_before brainmask.mgz -aux T1.mgz -surfs
}}}

Again, this will bring up the brainmask.mgz volume, the T1.mgz volume, and the surfaces for both hemispheres.

In your second terminal window, if not already open, open the surfaces in tksurfer:

{{{
tksurfer cp_before lh inflated &
tksurfer cp_before rh inflated &
}}}

This will open the inflated surfaces for both hemispheres in tksurfer.

The trouble with this subject has occured during the intensity normalization. Check the white surface and be sure it is including all of the white matter as it should. If you find an area that is not included as white matter be sure to check to see that the intensity is at (or very close to) 110.

You may need to open other volumes in order to see or fix the problem.  

Click [[FsTutorial/ControlPoints|here]] for detailed instructions on how you can fix it.

----
=== Correcting topological defects ===
Open the subject, '''topo_defect_before''', in tkmedit.

{{{
tkmedit topo_defect_before brainmask.mgz -aux wm.mgz -surfs

}}}

This will open the brainmask.mgz volume, the wm.mgz loaded as aux, and the surfaces for both hemispheres. 

Take a look at this subject, inspecting the various outputs that were mentioned in the [[FsTutorial/OutputData|previous exercise]] and see if you can identify what is wrong.

''Hint: It's a very small error in the posterior part of the brain.''

Once you spot the error, click [[FsTutorial/TopologicalDefect|here]] for detailed instructions on how you can fix it.  After you have fixed it, you can compare the original data to the a corrected and rerun version, '''topo_defect_after'''.  To view this corrected subject:

{{{
tkmedit topo_defect_after brainmask.mgz -aux wm.mgz -surfs

}}}

----
=== Talairach transformation ===

Now, take a look at the next subject, '''tal_before'''.

{{{
tkmedit tal_before brainmask.mgz -aux T1.mgz -surfs

}}}

Again, this will bring up the brainmask.mgz volume and the T1.mgz volume and the surfaces for both hemispheres.

In a second and third terminal window, if not already open, open the surfaces in tksurfer:

{{{
tksurfer tal_before lh inflated 
}}}


{{{
tksurfer tal_before rh inflated 
}}}

This will open the inflated surfaces for both hemispheres in tksurfer.

The trouble with this subject is a little tricky to figure out. The midline cutting planes are not actually on the midline, but the real root of this problem is in one of the very initial steps of recon-all. The talairach transform is bad and will need to be fixed.

You may need to open other volumes in order to see or fix the problem.  

Click [[FsTutorial/Talairach|here]] for detailed instructions on how you can fix it.

----
=== Editing the Aseg ===

We generally advise against editing the aseg.mgz unless absolutely necessary. Try using an xopts script first to change the intensity thresholds being used. Editing the aseg will add more variance to your data. Instructions on how to edit the aseg are [[TkMeditGuide/TkMeditWorkingWithData/TkMeditSegmentations|here]].
