[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/FSLFeatFreeSurfer previous] 

== Registering and viewing FSL Feat output overlayed on the surface ==


The functional analysis has been precomputed for this exercise by running Feat; Feat was setup using the Simple Model Setup, ABAB..., A=15 sec, B=15sec; and a Full analysis was performed to create fbert.feat. This exercise will use the precomputed statistical map, and the FreeSurfer volumes and surfaces, and will draw upon the lessons learned in the previous two exercises for registering volumes and displaying statistical maps as overlays.

To begin, first remove any results from any previous registrations and resamplings:
{{{
rm -rf fbert.feat/reg/freesurfer
rm -rf fbert.feat/reg_surf-*
}}}

=== 1.0 Registration ===


The registration process computes a matrix that maps the FEAT example_func to the subject's anatomical using FLIRT. This matrix can then be used in later steps to display functional maps on the anatomical volume and the surface. 

'''1.1 Computing the registration.''' [[BR]]

The program that performs the registration is called reg-feat2anat (which uses FLIRT to do the actual computations). Information about how to run this program and what this program is doing can be obtained with:
{{{
reg-feat2anat --help
}}}
Now, run the registration for bert
{{{
reg-feat2anat --feat fbert.feat --subject bert
}}}
Verify that this created directory fbert.feat/reg/freesurfer. There are several files with matrices in them. The most important one is anat2exf.register.dat.

'''1.2 Checking/Editing the registration.''' [[BR]]

You should ALWAYS visually check your registration. This is done with tkregister2. This program brings up a   GUI which allows you to inspect and interactively edit the registration matrix. It is a complicated program with lots of features. You can get a full help on it with:
{{{
tkregister2 --help
}}}
To check the registration computed in the previous step, run:
{{{
tkregister2 --reg fbert.feat/reg/freesurfer/anat2exf.register.dat \
            --mov fbert.feat/example_func.img --surf orig
}}}
You will see the following GUI window:

attachment:tkr-interface.jpg

You will also see an anatomical similar to the one on the left below. Pressing the "COMPARE" button will allow you to flip between the anatomical (left) and functional (middle). The green line is the orig surface. It is the same in both the anatomical and functional. The right is the same image as the middle without the surface.

attachment:tkr-anat-sag-151-small.jpg
attachment:tkr-func-sag-151-small.jpg
attachment:tkr-func-sag-151-nosurf-small.jpg

'''1.3 Navigating through tkregister2.''' [[BR]]

tkregister2 is controlled through the interface and through keypress commands. When using a keypress command, the image window must have control of the cursor; this can be accomplished by clicking in the image window. Here are some usefull commands.

A. To switch between the functional and anatomical, press the "COMPARE" button.[[BR]]
B. To change orientation, press the CORONAL, SAGITTAL, or HORIZONTAL button.[[BR]]
C. To change slice, operate the slider.[[BR]]
D. To change the functional brightness, change the value in the "fmov" entry box. Or you can use the 'i' keypress command to turn on automatic intensity normalization.[[BR]]
E. To toggle the surface on and off, use the 's' keypress command.[[BR]]

'''1.4 Evaluating the registration.''' [[BR]]

The first step in evaluation is to make sure that there was no catastrophic failure, eg, the functional is rotated by 90 degrees with respect to the antomical or is shifted by a large amount. Such failures are usually caused by failures in the registration to standard space (see below). 

The second step is to make sure there was not a left-right flip. This is tricky because the brain is very symetrical. However, the cortical folding patterns often have subtle asymetries. In general, you cannot see the folding patterns in the functional, but you can see the CSF which will also follow the surface (see the images above). Make sure that asymetries in the (green) surface are present in the CSF.

The final step is to check the alignment. This is done by making sure that green surface follows the contourof the CSF. 

'''1.5 Pitfalls.''' [[BR]]

There are several ways in which the registration may be good but can appear bad. First, don't evaluate the registration in areas known to have B0 distortion (eg, orbital frontal, medial temporal lobe). Second, be careful using the ventricles for alignment. The anterior portion is often susceptible to B0 distortion. Thrid, if it looks like the surface cuts through a CSF fold, look at adjacent slices to see if it lines up better. This can happen because functional voxels are so big. Finally, be careful trying to use what looks like the edge of the brain in the functional. For example, in the middle image above, it looks like the surface extends beyond the top of the brain. However, if we adjust the brightness (set fmov to 1; see image below), one can clearly see that the surfaces are actually in brain.

attachment:tkr-func-sag-151-bright-small.jpg

'''1.6 Editing the registration.''' [[BR]]

If for some reason you do not believe that the automatic registration is sufficiently close, you can edit the registration manually. tkregister allows you to translate, rotate, and scale the brain using the sliders on the right side of the GUI. All the modifications happen in the viewing plane. The rotations are about the red cross. When done, press the "SAVE REG" button. Note that if you modify the registration, don't re-run reg-feat2anat as that will overwrite your edits. As an exercise, try translating the functional. First, view the functional and then move the "TRANSLATE" slider. You will see the functional brain translate (the green surface will be fixed). DON'T save the registration (if you do, then just re-run reg-feat2anat).

=== 2.0 Overlaying the statistical map onto the bert's orig volume ===

Use the following command to display the zmap (zstat1.img) overlayed onto the bert's orig volume. It will display the automatic segmentation, and will also set the threshold at z=1.3:
{{{
tkmedit bert orig -aux brain -overlay ./fbert.feat/stats/zstat1.img \
    -overlay-reg ./fbert.feat/reg/freesurfer/anat2exf.register.dat \
    -fthresh 1.3 -fmid 2.3 -fslope 1 \
    -segmentation ${SUBJECTS_DIR}/bert/mri/aseg ${FREESURFER_HOME}/tkmeditColorsCMA
}}}

You should see the image below:[[BR]]
attachment:tkm-zstat1-cor-128-small.jpg

=== 3.0 Sampling statistical maps onto bert's surface ===

In order to display the statistical map overlayed onto the surface, the data in fbert.feat must be resampled. This is done with feat2surf. Documentation for what it does and how it does it can be obtained with:
{{{
feat2surf --help
}}}
To run it on this data set, run:
{{{
feat2surf --feat fbert.feat
}}}
Verify that this has created four directories under fbert.feat: reg_surf-lh, reg_surf-rh, reg_surf-lh-average7, and reg_surf-rh-average7. Each one of these directories will have a stats directory in which all the statistics from fbert.feat/stats have been resampled onto the surface. The average7 directories are resampled onto the common surface spaced (defined by average7).

=== 4.0 Viewing statistical maps onto bert's surface ===

To view the statistical maps on the right hemisphere, run tksurfer:
{{{
tksurfer bert rh inflated \
  -o ./fbert.feat/reg_surf-rh/stats/zstat1.mgh -overlay-reg-identity \
  -fthresh 1.3 -fmid 2.3 -fslope 1
}}}
Note that you can run the above tkmedit command (from a different window) simultanously with
the tksurfer command to visualize the same data on the volume and in the surface. You can 
then use the Save/Goto Point buttons to navigate between the surface and volume.

You should see the image below:[[BR]]
attachment:tks-zstat1-rh-lat-small.jpg

=== 5.0 Mapping automatic segmentations to the functional space ===

'''5.1 Mapping the segmentations''' [[BR]]

The cotical and subcortical segmentations automatically generated by freesurfer can be mapped into the functional space, which can be useful for doing region of interest (ROI) analysis. There are two commands to perform this: aseg2feat (subcortical) and aparc2feat (cortical). Information about them can be obtained by running them with --help. To run them on the bert functional data, run:
{{{
aseg2feat --feat fbert.feat
}}}
and
{{{
aparc2feat --feat fbert.feat
}}}
The these commands will create three files in fbert.feat/reg/freesurfer: aseg.img, lh.aparc.img, and rh.aparc.img. These are segmentations, meaning that each voxel has an interger value that corresponds to a particuar structure. The mapping from structure number to name for aseg (subcortical) is given in ${FREESURFER_HOME}/tkmeditColorsCMA. For aparc (cortical), it can be found in ${FREESURFER_HOME}/Simple_surface_labels2002.txt.

'''5.2 Creating binary masks''' [[BR]]

The segmentation for a particular structure can be extracted to create a binary mask (ie, a volume where the voxel value is 1 if it is in the structure and 0 otherwise). To make a binary mask of the left putamen, which has been assigned label 12 (see ${FREESURFER_HOME}/tkmeditColorsCMA), use the following command:
{{{
avwmaths ./fbert.feat/reg/freesurfer/aseg.img \
    -thr 12 -uthr 12 \
    ./fbert.feat/reg/freesurfer/lh.putamen.img
}}}
To view this binary mask on the anatomical:
{{{
tkmedit bert orig -aux brain \
    -overlay ./fbert.feat/reg/freesurfer/lh.putamen.img \
    -overlay-reg ./fbert.feat/reg/freesurfer/anat2exf.register.dat \
    -fthresh 0.5 -fmid 1 -fslope 1 \
    -segmentation ${SUBJECTS_DIR}/bert/mri/aseg \
    ${FREESURFER_HOME}/tkmeditColorsCMA
}}}

You should see the image below:[[BR]]
attachment:tkm-lh.putamen-cor-128-small.jpg

=== 6.0 Preparing functional data for group analysis on the surface ===

For group analysis of functional data (which won't be covered in this exercise), make sure the following files can be found inside each feat directory:
 * fbert.feat/reg_surf-lh-average7/stats/cope1.img if using '''GFEAT'''
 * fbert.feat/reg_surf-lh/stats/cope1.img if using '''mris_glm'''
For mris_glm, you can use the reg_surf-lh/stats/cope1.img for all the subjects in the analysis as the argument to the --i flag. We're still working on getting a nice GFEAT interface to the surface analysis.

=== 7.0 Troubleshooting ===

If the registration has catastropically failed, then check that the registration to standard space did not fail:
{{{
tkregister2 --targ $FSLDIR/etc/standard/avg152T1_brain.img \
            --mov fbert.feat/example_func.img \
            --fslreg fbert.feat/reg/example_func2standard.mat \
            --reg /tmp/tmp.reg.dat
}}}

=== 8.0 Overlaying zmap onto the FSL's standard volume ===

You can also use tkmedit to view your results on the FSL standard volume
instead of the individual's anatomical with:
{{{
tkmedit -f $FSLDIR/etc/standard/avg152T1_brain.img \
     -overlay ./fbert.feat/stats/zstat1.img \
     -overlay-reg ./fbert.feat/reg/freesurfer/std2exf.register.dat \
     -fthresh 1.3 -fmid 2.3 -fslope 1
}}}

