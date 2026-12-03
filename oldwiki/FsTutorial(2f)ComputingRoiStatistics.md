[wiki:Self:FsTutorial top] | [wiki:Self:FsTutorial/Visualization previous]
== Computing statistics inside an ROI ==
 *To follow this exercise exactly be sure you've downloaded the [wiki:Self:FsTutorial/Data tutorial data set] before you begin.  If you choose not to download the data set you can follow these instructions on your own data, but you will have to substitute your own specific paths and subject names.

As in the previous exercise, run the following commands to load the average surface into tksurfer:
{{{
cd $FREESURFER_HOME/subjects/buckner_data/tutorial_subjs/group_analysis_tutorials
setenv SUBJECTS_DIR ${PWD}
tksurfer average lh inflated
}}}
Then, load in the file {{{lh.my_gender_age.glmdir/age/sig.mgh}}} in the stats directory by selecting '''File -> Load Overlay'''.

Next, to define a label that marks a region of interest (ROI) on the surface, first right click in the graphics window to clear any marked vertices. To outline the region that the label should be drawn, make a series of left clicks on the surface. Then click the "Make Closed Fill Boundary" icon in the tools window (located second from the left in the group of four icons, and appearing like a pencil drawing a closed line). This should connect the points you clicked, drawing a yellow or red line between them. If it seems to hang for a while, press Ctrl-c to cancel the line and try again. The ROI should look like the one shown outlined in red in the image below:

attachment:tksurfer-roi-closed2.jpg

To fill the label, click once in the middle of the polygon and then click on the "Custom Fill" icon to the right of the close line tool. (The icon appears as a paint bucket on top of a blue blob of paint.) This action will raise a dialog box with several fill options. Select the one that says "Up to and including boundaries" and then click the fill button. As a result, the ROI should appear like this:

attachment:tksurfer-roi-filled2.jpg

In order to plot statistics averaged over this new ROI, first select the label using
'''Tools -> Labels -> Mark Selected Label'''. Tksurfer indicates that the ROI is selected with the label's background color turns to white as shown below:

attachment:tksurfer-roi-selected2.jpg

Next, load the file {{{lh.my_gender_age.glmdir/y.fsgd}}} in the stats directory by selecting '''File -> Load Group Descriptor File'''. This raises an empty plot in a separate window. Select '''Tools -> Group -> Graph Marked Vertices Avg''' to update the plot with the data averaged over the selected ROI:

attachment:tksurfer-roi-plot.jpg

Finally, save an image of this plot to a TIFF file for including in a publication or presentation: select '''Tools -> Group -> Save Plot to Postscript File'''. Also save the plot data to a table in a tab-delimited format for analysis using other software packages, select '''Tools -> Group -> Save Plotted Data to Table'''. In the shell, type the following commands to confirm the data was written with the right format:

{{{
# For both files:
ls -l path/data_file path/tiff_file

# For the data file, you should be able to read the data in text format:
cat path/data_file
}}}
