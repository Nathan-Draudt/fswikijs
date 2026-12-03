[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/morphAndRecon previous]

== Visualizing an Initial Surface ==

Assuming an initial surface has been successfully created through the required series of steps, this exercise shows how to visualize the step-by-step results with tkmedit and tksurfer. In this example, the data set of subject '''bert''' will be used for demonstration; make sure the $SUBJECTS_DIR is set right. For surfaces, the example below demonstrates how to view the results from the right hemisphere (rh) mapping. To view the left hemisphere (lh) results, replace '''rh''' with '''lh''' in the commands below. First, set the subjects directory environment variable:
{{{
cd FSTutorialDataSet
setenv SUBJECTS_DIR ${PWD}
}}}

'''Cut''' [[BR]]
The cutting step separates the left hemisphere (lh) from the right hemisphere (rh).  The cutting planes are automatically found in order to both separate the hemispheres and prevent the brain stem from being included as cortical surface. 

'''Fill''' [[BR]]
In this step, the white matter voxels for each cortical hemisphere are estimated with a region-growing method, starting from a seed point in the white matter of each hemisphere.  The end result is a solid block of voxels without any internal holes or non-connected voxels.  Right hemisphere voxels are assigned a value of 80 (gray).  Left hemisphere voxels are assigned a value of 255 (white).

The output of the fill step is saved as $SUBJECTS_DIR/bert/mri/filled.mgz, which can be visualized in tkmedit by running this command in an xterm:
{{{
tkmedit bert filled.mgz
}}}
The output of the fill step should look like the image shown below. This dataset is now ready for surface processing.

attachment:bert-filled.jpg

'''Tessellate ''' [[BR]]
The Tessellate White Matter step connects the surfaces of the filled white matter voxels into a continuous surface.  The boundary between filled and unfilled 1 x 1 x 1 mm voxels is tessellated to generate a surface that typically consists of about 150,000 vertices for each hemisphere. 

The output are saved as: [[BR]]
${SUBJECTS_DIR}/${SUBJ_ID}/surf/rh.orig  and[[BR]]
${SUBJECTS_DIR}/${SUBJ_ID}/surf/lh.orig

Run the following command to visualize the surfaces:
{{{
tksurfer rh orig
}}} 
The white matter surface for the right hemishpere should look like the one shown below:

attachment:bert-rh-tessellate2.jpg

'''Smooth''' [[BR]]
In this step, the reconstructed white matter surface of the right hemisphere (rh.orig) is smoothed.  The orig surface is smoothed using a deformable template algorithm.  The algorithm works by moving each vertex according to the vector sum of a curvature-minimizing force and an MRI force that prevents each vertex from penetrating the white matter.  An initial estimate of the mean curvature is computed from the smooth surface.

The output files written by this procedure are:

surface: ${SUBJECTS_DIR}/${SUBJ_ID}/surf/rh.smoothwm [[BR]]
curv: ${SUBJECTS_DIR}/${SUBJ_ID}/surf/rh.curv

The left hemisphere surface and curvature are then calculated in the same way.

The smoothed white matter can be viewed in a similar way:
{{{
tksurfer rh smoothwm
}}}
Look at the image below to see the difference between the smoothed and the original white matter surface.

attachment:bert-rh-smoothwm2.jpg

'''Inflate''' [[BR]]
This step inflates the right hemisphere surface (rh.smoothwm) while attempting to minimize metric distortion. It generates files {{{lh.inflated}}} and {{{rh.inflated}}}, which have also been saved in ${SUBJECTS_DIR}/bert/surf/. To view the inflated surface, type this command in an xterm:

{{{
tksurfer bert rh inflated
}}}
Tksurfer should display something like this:

attachment:bert-rh-inflated2.jpg


