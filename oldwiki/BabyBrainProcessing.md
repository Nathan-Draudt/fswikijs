#acl BabyBrainGroup:read,write,delete,revert All:

'''Tutorial accessories'''
tutorial dataset
manual


'''Data Location for finalized data:'''

Summary information: /autofs/space/erdos_003/users/lzollei/my_stuff/research/EGrant/ToSegment/summary-segmentation.ods

Summary of segmentation volumes: /autofs/cluster/con_001/users/lilla/BabyProjects/CNYSegmentations/segmentation-stats.ods

 * /autofs/cluster/con_001/users/lilla/BabyProjects/CNYSegmentations -- directory for all manually segmented cases
 * /autofs/cluster/con_001/users/lilla/BabyProjects/DataWithGMWM       --  directory for all manually segmented cases where GM/WM separation exists (Note, the cases are soft linked from the former to here!)

Both of the above folders contain at least the following files for each case:

 * age.txt
 * mprage.mgz
 * manualsegmentation.mgz

'''After segmentation has been finalized, complete the following steps:'''

 * Move segmentation to /autofs/cluster/con_001/users/lilla/BabyProjects/CNYSegmentations/
and call the segmentation manualsegmentation.mgz. The subject folder should also contain an age.txt file and the mprage.mgz based upon which the
segmentation was done.

* Make the segmentation file "read-only" so that accidental overwrites are prevented

* Update scripts/subjects.csh file in the same folder to reflect the availability of the new subject.

* Update DataWithGMWM/scripts/subjects.csh is the manual segmentation has GM/WM separation and include a link to the subject from DataWithGMWM.

* Update the two summary ods files with the new information:

/autofs/space/erdos_003/users/lzollei/my_stuff/research/EGrant/ToSegment/summary-segmentation.ods
/autofs/cluster/con_001/users/lilla/BabyProjects/CNYSegmentations/segmentation-stats.ods

* Take pics of the current age distribution of the segmentations. Edit this file:
/autofs/space/erdos_003/users/lzollei/my_stuff/research/EGrant/ToSegment/display_numbers.m
and then run it in Matlab.



The manually sgemented files onlyget transferred to this location when they are finalized, i.e. checked by a radiologist. The manualsegmentation.mgz file should be made read-only after being transfered to this directory so that accidental overwrites are prevented. You can do that by"

''chmod a-w filename.mgz''

The scripts directories contain:

 * subjects.csh
 * register.subjects.ANTS.csh
 * create_wm_surfaces_mprage.csh  --

'''Data Location for diffusion data'''

/autofs/space/erdos_003/users/lzollei/my_stuff/research/EGrant/ToSegment/*/DiffExperiments

'''Diffusion processing Stream'''

 1. dt_recon
  * locate the diffusion scan in your DICOM directory (useful file to look at is the toc.txt file)
  * run the following command after specifying the following variables: dicomdir, dicomfile, subj, outdir
  * dt_recon --i $dicomdir/$dicomfile --s $subj --o $outdir/$subj --no-reg
  * The above will take about an hour to run. It goes through the following steps:
   * unpacking the dicom
   * eddy current correction
   * tensor fitting
   * scalar map computation
   * (registering to anatomical space -- only if the --no-reg flag is not used)
  * Because of the vastly different types of diffusions scans that we are getting there are problems that can arise along the way. The most frequent one happens at the tensor fitting (mri_glmfit) stage, when the correct bvecs and bvals cannot be recovered from the dicom files. In order to remedy that, you will need to find (or create) the correct bvec and bval files and run the following:
   * set cmd = (mri_glmfit --y $outdir/dwi-ec.nii.gz --glmdir $outdir                      --dti bvalues.txt bvecs.txt)

 1. dtk
  * this provides pre-processing similar to the above (no eddy-current correction by default though) and can also do deterministic tractography
  * you will need the dicom file (or the eddy current corrected version of it) and the number of bvecs and the bvals
  * has a GUI interface so easy to experiment with

 1. Tracula
  * see [[http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Tracula|Tracula on the wiki]]

 1. Probabilistic Tractography
  * unpacking the DICOM files (if dt_recon works, that is good, otherwise will need to use load_dicom)

  * preps for bedpostx (eddy current correction, brain masking, register anatomical and diffusion space)

  * run bedpostx (see [[http://www.fmrib.ox.ac.uk/fsl/fdt/fdt_bedpostx.html|FSL link]])

  * run probtackx (see [[http://www.fmrib.ox.ac.uk/fsl/fdt/fdt_probtrackx.html|FSL link]]) - for this will need seed and target ROIs

''An example in progress for the above processing can be seen in /autofs/space/erdos_003/users/lzollei/my_stuff/research/tests/Alek/scripts. Note, files here are not cleaned up so will need serious editing before they can be used on a new case.''

Other useful commands are: dcminfo, dcmdump, dcm2nii

'''Neonatal Diffusion Processing for Thalamic Sub-segmentation <<BR>>'''

/homes/3/lzollei/research/cluster/NeonatesDiff

* Helpful links for brain parcellation

http://neuromorphometrics.org:8080/Seg/html/parcellation/index.html

http://www.dartmouth.edu/~rswenson/Atlas/AxialT1MRI/AxialT1MRI1A.html

http://www.talairach.org/applet.html

http://www.getbodysmart.com/ap/nervoussystem/cns/brain/cerebrum/cortex/landmarks/tutorial.html



* Helpful links for brain segmentation

http://headneckbrainspine.com/web_flash/newmodules/Brain%20MRI.swf


'''Using Cintiq for the segmentation<<BR>>'''

 * Mac Setup

Under system preferences click on 'wacom tablet' and then 'grip pen' to configure the pen button functions. For ease of use you can program each of the two buttons on the pen as both 'modifiers' the bottom one as the '''shift''' key and the top one as the '''CTRL''' key. That way when you outline a structure you can press the top key and tap inside the outline to fill. Additionally, when you're in the "navigate" menu in freeview you can hold down the buttom key and move the pen around as you would the mouse to adjust the contrast. Lastly, if you draw voxels you don't want you can click the bottom key and redraw over them to delete.

After you've programmed the pen, click on 'functions' to program the side buttons. for each one click 'keystroke' and click in the box to  type whatever combination of keys you would like to activate. You must then enter something as the 'name' in order to save it.  Good functions to program would be '''CTRL+Z''' for "undo." You must then name it undo and save. You can also program 'page up' save it, and then for the next 'page down'. this way you can scroll through the volume without a keyboard. It may also be helpful to program things like copy and paste. By programming all the keys in this way, you may use the cintiq completely without keyboard or mouse.

 * Linux (CentOS 6) Setup
Command-line:'xsetwacom' allows you to configure the buttons for wacom devices from the command-line, although the button naming scheme it uses is not quite intuitive.  Any xsetwacom commands you use will be user-specific and will need to be saved somewhere, ideally in the .cshrc or as an alias the user can run.

example commands for setting stylus buttons
{{{ 
xsetwacom --set "Wacom Cintiq 21UX2 stylus" Button 2 "key shift" 
}}}

{{{
xsetwacom --set "Wacom Cintiq 21UX2 stylus" Button 3 "key control" 
}}}

xsetwacom help
{{{ 
Usage: xsetwacom [options] [command [arguments...]]
Options:
 -h, --help                 - usage
 -v, --verbose              - verbose output
 -V, --version              - version info
 -d, --display "display"    - override default display
 -s, --shell                - generate shell commands for 'get'
 -x, --xconf                - generate xorg.conf lines for 'get'

Commands:
 --list devices             - display detected devices
 --list parameters          - display supported parameters
 --list modifiers           - display supported modifier and specific keys for keystrokes
 --set "device name" parameter [values...] - set device parameter by name
 --get "device name" parameter [param...]  - get current device parameter(s) value by name 
}}}


GUI (graphical user interface): On CentOS 6 you should be able to configure all the buttons (except the buttons on the stylus) by just going to System->Preferences->Wacom Tablet which runs a GUI called 'gnome-wacom-properties'.  To set the stylus buttons to key combinations which are not available in the drop-down menu in the GUI, you will have to use the xsetwacom command-line.  Below is a snapshot of a typical button setup for the Wacom Cintiq 21UX.

{{attachment:wacom_button_setup_cintiq_21UX.jpeg}}

 * Hints

When using a smaller tablet to segment, '''CTRL+P''' is a helpful shortcut which makes the side menu disappear and reappear, allowing you more space to view the brain. Additionally, there is a small track pad on the side of most Cintiq tablets which will zoom in and out on the volume when you run your finger along it.

'''Creating Surfaces'''

'''Creating Summary Table'''

Excel sheet with lable volume information and plots.

Insert table with the current list of Subjects and who is segmenting them!
<<BR>><<BR>>
<<BR>>

= Tips and Checklists for Segmentations and Segmentation Review =<<BR>>
<<BR>><<BR>>
'''Before Submitting a Segmentation for Review:'''

Check all structures and sulci have been clearly delineated (IE, Calcarine, superior temporal)

Check borders of major structures in all three planes. Do they make sense? Are they extremely jagged? Fill in any structures that become illogically disconnected (IE, posterior part of Putamen/Pallidum)

Check that vermis appears straight in the axial view (unless your brain is not reoriented, then just clean it up)

use the axial and sagittal view to verify your cerebellum and cortical segmentation are not grabbing any non brain (skull, nerves, sinuses)

use the axial view to clean up internal capsule (thalamus or Caudate and Globus Pallidus should never touch. Clean up the shape of the thalamus and thalamus/VDC border in this view.

In the Axial and sagittal view, clean up and verify the location and shape of the amygdala and that the lateral ventricle separates the hippocampus and amygdala with neither crossing over. 

Verify that borders between brain-stem structures appear straight and logical in the axial view and that there are no missing/unlabeled voxels. Check that the borders within the brainstem are straight in the coronal view as well. 

check the border between hemispheres is straight in the mid axial slices. 

'''Reminders:'''

Ventricles should always be surrounded by white matter. The choroid plexus can be deceiving, oftentimes your ventricles are larger that you think in the mid and posterior slices. Place your cursor on the area in question and switch the axial view to check. 

The sagittal view is good for verifying the borders of the Hippocampus and Amygdala. Turn on and off your segmentation to double check all of the hippocampus is being included. Your amygdala should appear anterior and superior to the hippocampus and is rounded in all views. Ventricle separates the two. 
By the time the temporal lobes separate completely the amygdala has either disappeared or is very small.

The Putamen and Pallidum should be surrounded by white matter if you're segmenting GM/WM. Don't forget the thin strip of WM lateral to the putamen. The inferior border of the globus pallidus is often the vessel that appears.

VDC is surrounded by WM. In the mid and anterior slices, the VDC should appear as a diagonal line extending from the inferior border of the thalamus and will always be medial to the optic nerve. 

There is a thin strip of WM that extends under the hippocampus. This is easy to see in the sagittal view.

The Accumbens should connect with the putamen by a straight vertical line between both. 

The optic chiasm should not be labeled. 

In the posterior coronal slices, the thalamus should appear as an elongated diagonal oval shape connecting the lateral ventricle superiorly and touching the hippocampus inferiorly. In the anterior slices it becomes a more heart shaped structure. 

'''Checklist for checking Segmentations:'''

are all minor structures (VDC, Accumbens, 4th ventricle) and sulci traced?

''SAGITTAL VIEW''

Check hippocampus and amygdala in the sagittal view, turning on/off segmentation to verify borders. 

Check inferior border of putamen/pallidum in the sagittal view. Check border between putamen and pallidum in the axial view, adjusting contrast and window level. Add any missing WM surrounding structures and connect at any points they disconnect. 
 
Check diagonals of brain-stem segmentation. Also remember the inferior part of the VDC should be brought down to touch the superior part of the pons. 

Check that anterior border of the VDC extends all the way to the (coronal) slice where the optic nerves crose over. 

Clean up ventricle/thalamus/caudate/vdc borders, make sure they make sense and are clean.  

Turn off segmentation to check the putamen/pallidum segmentation.

''AXIAL VIEW''

Check VDC/thalamus in the axial view. The interface should make sense (no voxels of thalamus randomly in the VDC, clean up the border between the two. 

Check the later ventricle segmentation is including the choroid plexus in the suprior axial slices. Use this opportunity to check the caudate segmentation as well. 

As you scroll inferiorly check that the L/H thalamus border is straight and that the fimbria and corpus callosum are labeled as WM. (WM surrounding lateral ventricles, even medially. 

Check internal capsule is preserved in axial view (caudate/thalamus and globus pallidus should never touch)

As you keep scrolling check the shape of hippocampus and amygdala in this axial view. Make sure the ventricle is segmented  and separates the two with a hook-like shape. 

Continuing inferiorly, check the lateral borders of the cerebellum are straight and not including dura, check that the vermis is the right width and straight. Check that the brain-stem borders are not jagged and that the shape of the pons/cerebellum border makes sense. 
