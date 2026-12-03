These are answers to the 'Study Questions' in the [[https://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials |FreeSurfer tutorials]].

<<TableOfContents>>

----
= Inspection of Freesurfer Output =

<<Anchor(Input)>>
== What is the input for FreeSurfer? ==

A T1-weighted (MPRAGE) image, 1 mm isotropic

<<Anchor(VolSurf)>>
== What is a volume and a surface? ==

A volume is a 3D data set that typically contains either intensity information from the original MRI or the results of segmenting the data into tissue classes. A surface is a reconstructed boundary. 

<<Anchor(Volumes)>>
== What are the three most common volumes and what do they contain? ==

1. '''brainmask.mgz''' : skull-stripped volume primarily used for troubleshooting

2. '''wm.mgz''' : white matter mask also used for troubleshooting

3. '''aseg.mgz''' : subcortical segmentation volume

<<Anchor(3DSurf)>>
== Which surfaces can be viewed in 3D? ==

The pial, white, and inflated surfaces. The following are examples of overlays: sulcal and curvature maps, thickness maps, and cortical parcellation.

<<Anchor(AccurateSurf)>>
== Which surfaces are not intended to be accurate? Why doesn’t this matter? ==

Areas around the hippocampus and amygdala, and around the midline cut. This doesn't matter because these are subcortical structures, they do not need to be defined by surfaces.

<<Anchor(OpenFV)>>
== What is the command for opening Freeview? ==

freeview -v /path/to/mri/dir -f /path/to/surf/dir

<<Anchor(OpenCoords)>>
== Using the “--help” flag as a resource, how might you open volume brainmask.mgz at coordinates 175, 105, 145? ==

freeview -v brainmask.mgz --slice 175 105 145

----
= ROI Analysis =

<<Anchor(Atlas)>>
== Which atlas does the aparc+aseg.mgz use? How do you view the other atlas? ==

The aparc+aseg.mgz uses the Desikan-Killiany atlas.To view the Destrieux atlas load <subjectname>/mri/aparc.a2009+aseg.mgz

<<Anchor(SegTable)>>
== What are the commands needed to create and open a table of segmentation volumes with multiple subjects? ==

{{{
asegstats2table 
- subjects 004 021 040 067 080 092 (subject files)
- segno 11 17 18 (ROIs you wish to get stats on)
- tablefile aseg.vol.table 
}}}
To view:
less aseg.vol.table OR gedit aseg.vol.table

<<Anchor(SegTable)>>
== What structure is #1035 on the look up table (LUT)?  What number would you use to look up the Left-Caudate?  How could you find this information using Unix?  How could you find this information online? ==

Structure #1035 is ctx-lh-insula. The number to look up the Left-Caudate is 11. This information can be found using Unix with the command "less $FREESURFER_HOME/FreeSurferColorLUT.txt" or online at https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/AnatomicalROI/FreeSurferColorLUT.

----
= Group Analysis =

<<Anchor(Contrasts)>>
== What is a contrast? ==

A vector that specifies the hypothesis we are testing. 


<<Anchor(ContrastFile)>>
== Which type of file does FreeSurfer not automatically create? Why not? ==

The contrast matrix file is not automatically created by !FreeSurfer because it depends on the hypothesis you want to test.


<<Anchor(CorrelationColors)>>
== What colors are associated with a negative and positive correlation? ==

Blue indicates a negative correlation while red indicates a positive correlation. 


<<Anchor(CorrelationColors)>>
== What does the threshold of 4 mean?  What would the threshold be if the p-value was < 0.001?  What about < 0.05? ==

A threshold of 4 means vertices with p < 0.0001 uncorrected will have color (4=-log10(0.0001)). If the p-value was <0.001 then the threshold would be 3 (3=-log10(0.001)). If the p-value was <0.05 then the threshold would be 1.3 (1.3=-log10(0.05)).

<<Anchor(DOF)>>
== What was the DOF for this experiment? ==
The degrees of freedom (DOF) for this experiment is 36.

<<Anchor(FWHM)>>
== What was the FWHM? ==
The full width half max (FWHM) of this experiment is 13.629911.

<<Anchor(frames)>>
== How many frames does beta have? Why? (hint: run mri_info on lh.gender_age.glmdir/beta.mgh) ==
This experiment has 4 frames because the experiment has an offset for each group and a slope for each group.

The number of frames relates to the number of modeled effects in the analysis. Eg, if you have two groups, then the number of frames will be two. If you have two groups plus age, then you will have 4 frames: an offset for each group and an age slope for each group. Like DOF and FWHM, this is not critical to understanding the analysis, it is just a way for them to connect the output to things they already understand about doing an analysis.

----
= Clusterwise Correction for Multiple Comparisons =

<<Anchor(SimulationInformation)>>
== Where is the information from the simulation stored? ==

A simple text file called a CSD (Cluster Simulation Data) file.

<<Anchor(CorrectionSteps)>>
== What are the steps for correcting for multiple comparisons after we have the distribution of maximum cluster size? ==

1.Going back to the original data.

2.Thresholding using same level and sign.

3.Finding clusters in thresholded map.

4.For each cluster, p = probability of seeing a maximum cluster that size or larger during simulation.


<<Anchor(Clusters)>>
== When running a simulation, what does the line cwp 0.05 indicate? What value should be used to see all the clusters? ==

This means that clusters that have cluster-wise p-values of less than 0.05 will be kept. To see all the clusters set to .999. 

----
= QDEC =

<<Anchor(QdecInput)>>
== What is the primary input to Qdec? ==

A text file (qdec.table.dat) in the subjects directory that contains the subject IDs and discrete and continuous factors in table format. 

<<Anchor(QdecPurpose)>>
== What is Qdec designed to do? ==

Aid researchers in performing inter-subject and group averaging and interface on morphometry data. This is a GUI front end to the mri_glmfit binary which is used to model the data as a linear combination of effects related to variables of interest, confounds, and error. 

<<Anchor(Preprocess)>>
== What are the necessary steps for preprocessing the data? ==

Running recon-all (with the -qcache flag) for the group subject data - need to have fsaverage in the SUBJECTS_DIR.  Creating the input for Qdec and saving it in the subjects directory

<<Anchor(FindClusterAndGotoMax)>>
== What does FindClustersAndGotoMax on the Display tab do? ==

It finds clusters based on the currently selected display threshold, outputs a table of results, and produces a plot based on the data.

<<Anchor(QdecCommand)>>
== What would you type into the terminal to map rh.occipital.label (created on fsaverage) onto subject 020? ==

mri_label2label --srclabel rh.occipital --srcsubject fsaverage --trgsubject 020 --trglabel rh.occipital --regmethod surface --hemi rh

----
= Troubleshooting your output =

<<Anchor(WatershedParameter)>>
== What watershed parameter should be used to start if there is too much skull remaining? What if part of the brain is missing? ==

If there is too much skull remaining the watershed parameter should be 15 and if part of the brain is missing it should be 35. 

<<Anchor(ControlPoints)>>
== Where should control points be placed? ==

Control points should be placed in areas of white matter that have a voxel intensity less than 110 and away from gray matter to avoid partial voluming. 

<<Anchor(PialEdits)>>
== Which volume should you edit when the pial surface includes too much? ==

You should edit the brainmask.mgz.

<<Anchor(WhiteMatterEdits)>>
== Which volume should you edit when the error affects the white matter? ==

You should edit the wm.mgz.

<<Anchor(WhiteMatterEdits)>>
== What flag can you use with recon-all if you’re not sure where in the processing stream your edits begin? ==

You should run -all  (note: this will run through the entire recon-all command) or -make all if using the development or 5.3 !FreeSurfer versions. 

<<Anchor(ControlPointsSaving)>>
== Where should you save control point files and what is the proper naming format? ==

You should save them in the subject’s tmp directory and name them control.dat.

<<Anchor(ControlPointsViewing)>>
== When viewing edits after running recon all, how can you check to see if your control points corrected any segmentation errors? What other files would you load? ==

Load the control.dat file from the subjects tmp file over the newly edited brain to see if they had any effect. You can also load the wm.mgz, pial or white surface. 

<<Anchor(ControlPointsViewing)>>
== You’ve added control points and made brainmask edits to subject 005.  What recon-all flags do you use?  What does your command look like? ==

You should use the flags: -autorecon2-cp & -autorecon3. The command line would look like: recon-all -autorecon2-wm -autorecon3 -subjid 005

<<Anchor(ControlPointsViewing)>>
== When should brain.finalsurfs.manedit.mgz edits be made?  ==

When there are problems involving pial surface misplacement such as when parts of the pial surface have extended into the cerebellum in certain areas. 

----
= Multimodal Analysis =

<<Anchor(ImagingPlane)>>
== Which imaging plane(s) (axial/horizontal, sagittal, coronal) move on on the x axis when you drag the X (L-R) Translate bar?  ==

The axial/horizontal & coronal imaging planes. 

<<Anchor(Registration)>>
== Which value in the register.dat.mincost file indicates the quality of the registration? What value should this be below? ==

The first value in the register.dat.mincost file indicates the quality of the registration. A value below 0.5 indicates a good registration. 


<<Anchor(MultimodalCheck)>>
== What is the first thing to check when processing fMRI data?  ==

The registration of the functional volume and the anatomical surfaces.


<<Anchor(Negative)>>
== What would you do if you wanted to run the negative functional constraint? ==

You would need to change the masksign flag in mri_segstats to neg. (--masksign neg) 

<<Anchor(AnatomicalAnalysis)>>
== What is the only step that is different from the anatomical analysis?  ==

The assembling the data is the only different step. 
----
= Longitudinal Processing, Edits and Post-Processing =

<<Anchor(ProcessingSteps)>>
== What are the three processing steps and what do they mean?  ==

1.CROSS - cross-sectional analysis and processing

2.BASE - creates the within subject template and the directory contains the results for the average anatomy of the subject across time

3.LONG - creates two longitudinal runs that create directories which contain the final and more reliable and accurate processing results 


<<Anchor(RegistrationFails)>>
== What happens if the across time registration fails?  ==

The image will appear blurry or have ghosting. 

<<Anchor(SkullStrip)>>
== What is the best way to fix a skull strip error and where can this be edited?  ==

The best way is to adjust the watershed parameters on the cross-sectionals.

<<Anchor(ControlPointAddition)>>
== Which stages can control points be added to?  ==

Control points can be used in any of the three stages. 

<<Anchor(ControlPointAddition)>>
== Where should white matter edits be made? ==

White matter edits should be made to the wm.mgz on the base, however you can make changes to all of the stages. 
