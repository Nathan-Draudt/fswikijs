[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/morphAndRecon previous]

== Using Control Points to Fix Intensity Normalization ==

Sometimes the intensity normalization step will fail because it cannot determine the proper intensity for white matter.  The result is an erroneous white matter segmentation.  A control point is a manually selected location in the volume that the user feels sure is inside the white matter boundary.

'''Manually Selecting Control Points'''

Go into the control_points_tutorial directory, set your SUBJECTS_DIR environment variable to the current directory, and open the 111_before brain volume with tkmedit:

{{{
cd $FREESURFER_HOME/subjects/buckner_public_distribution/FsTutorialDataSet
setenv SUBJECTS_DIR ${PWD}
tkmedit 111_control_points_before brain.mgz &
}}}

Control points are created using tkmedit. Inside tkmedit, enable editing of control points by selecting '''Tools -> Edit Ctrl Pts'''. Middle-clicking will create a control point; right-clicking will delete a control point. As you select control points, they will appear as small green crosshairs.  Select a total of about 20 control points per volume, and space them throughout different areas of the brain as well as in different slices.  

attachment:ctrl.jpg

After creating control points, go to '''File -> Save Control Points'''; this will create a file called <subject name>/tmp/control.dat.  

'''Re-running the Intensity Normalization'''

Once the control points are saved in a .dat file, they can be loaded in as an argument to recon-all.  To re-run the first stage of recon-all with control points, use the -usecontrolpoints flag:

{{{
recon-all -subjid <subject name> -normalization -usecontrolpoints
}}}
