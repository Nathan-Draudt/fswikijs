#acl ExvivoGroup:admin,read,write,delete,revert

''This wiki is viewable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Histology.aspx
----
<<BR>>
<<BR>>

== Histology Registration ==

A pipeline for registering histology images to MR using blockface images as an intermediate step:

 1. Blockface Image Segmentation (new)
  * crop images to maximal bounding box plus offset
  * find microtome adjustment and align later slices to earlier ones
  * scale images to the MRI resolution
  * compute histogram of red-blue channel (after bluring images) and segment based on minimum
  * blur and threshold mask
  * select single component at the center of the image
  * optional the following fine tuning steps (usually not necessary):
  * blur segmentation mask with 35 pixel box filter (background 0, uncertain 0<i<255, foreground 255)
  * build, normalize and smooth 3D histogram (RGB) for both background and foreground
  * refine segmentation based on histogram

 1. Normalize All Images
  * compute local entropy images (entropy based on neighborhood)
  * combine with the segmentation mask using a blending function and weight parameter beta (=0.5 usually)

 1. Register Blockface with MRI
  * perform affine (rot,trans,scale,shear) registration using downhill simplex with mean absolute diff between normalized volumes
  * perform non-linear registration (variational flow, see Sand and Teller)

 1. Register Histology with MRI
  * extract 2D MR slice based on non-linear registration for each blockface image
  * rigidly (rot,trans) register normalized histo slice to normalized MR slice (6 DOF) using downhill-simplex
  * perform non-linear 2D registration (variational flow, Sand and Teller)


== Histology registration program ==
The directory from which you run '''histo_register''' must contain '''varMotion.conf''' and '''varCorres3D.conf'''.  These hold parameters for the registration algorithm.

The program uses a '''dataPath''' setting to determine the location of all input/output files (''i.e.'', the subject directory).  You can set the subject directory as the '''dataPath''' in '''path.conf''', which should be in the directory from which you run the executable.  Alternatively, you can specify the '''dataPath''' as the first command line argument to '''histo_register'''.

Create''' histo_register_script.txt''' in the subject directory.  This will contain a sequence of commands to run. (The script is executed when you run '''histo_register''' without any arguments.)  You can comment out script lines with the # symbol.

You can also run a single command on the command line using this syntax: '''histo_register [''command_name''] [''args'']'''

To see a list of commands, run '''histo_register cmdlist'''.  Currently the best source of information about individual commands is the source code and source code comments.  (Some commands are documented below in the '''Other commands''' section.)

== Histology registration data ==
The program assumes that the histology images have the desired final orientation and that the blockface and MR data are oriented the same way as the histology (to within around 30 degrees).  The algorithm also assumes that all the histology images have roughly the same orientation (again to within around 30 degrees).  Incorrectly oriented images can be corrected using the '''vrotate''' command (see below) or '''Image``Magick'''.

Place the data in the following locations:

 * '''[''subject'']/histo/raw/*.png''' (Note: we assume that the file names are of the form '''I29_mtl_gallyas_''A''_''B''_''W''.png''' where '''''A''''' and '''''B''''' are slice numbers and '''''W''''' is the wavelength (700 or 800); the '''''B''''' position may be omitted if the slide contains just one slice.)
 * '''[''subject'']/blockface/raw/*.jpg''' (Note: we assume that the blockface image set contains one image per slice.  It should not contain any duplicates or missing slices, so that the blockface image indices correspond correctly with the histology slice numbers.  Verify that there are no blockface images with ice on the block surface.)
 * '''[''subject'']/mri/flash20.mgz'''
 * '''[''subject'']/mri/T1.mgz''' (Note: this is not required for fomblin scans.)

== Running histology registration ==

 1. Run '''mconv''' to convert the MR volumes to images.  This is step is performed because '''histo_register''' generally works with image sets rather than volume files.  Make sure the tissue orientation matches the histology images.  (If not, you can rotate the data in freeview or use '''vread''' for 3D rotations or use '''vrotate''' for 2D rotations.). 
  * Inputs: {{{mri/flash20.mgz}}} (and maybe {{{mri/T1.mgz}}})
  * Output: {{{mri/rawFlash/}}} (and maybe {{{mri/rawT1/}}})

 1. Manual foreground/background labeling, only if not Fomblin scans:
  * Create a '''[''subject'']/mri/segLabel '''directory.  Copy every hundredth MR slice from '''[''subject'']/mri/rawT1''' to this directory.  (Note: this step is not required for fomblin scans.)
  * Label the images in '''[''subject'']/mri/segLabel''' using your favorite image editing software.  Use blue pixels for the background and red pixels for the foreground.  Don't label the area outside the sample tube.  (Note: this step is not required for fomblin scans.)

 1. Run '''mprep''' to segment foreground/background in all MR images (either based on manual labels or on threshold).  Check the foreground/background segmentation results in '''[''subject'']/mri/seg'''.  If the segmentation is poor outside blockface volume, you may delete those slices from '''[''subject'']/mri/seg'''.  (The algorithm assumes that the segmented MR volume is a superset of the blockface volume.)  If the segmentation is not good inside the blockface volume, you may need to label more slices or more points in the existing slices. The command '''mprep''' is equivalent to '''mseg''' if label files exist in ''mri/segLabel'' or to '''mthresh''' without label files.
  * Input path: {{{mri/rawFlash20}}} (and {{{mri/rawT1}}} if label)
  * Output path: {{{mri/seg}}} (and {{{mri/segLabel}}} if label)

 1. Run '''btable [''N'']''' to confirm the blockface-histology index mapping.  Here '''''N''''' is the index of the blockface image corresponding to the first histology slice (not necessarily the first stained and scanned histology slice).  Confirm that '''[''subject'']/blockface/mapping.txt''' matches the sectioning notes (at least in the region of interest).  The first columns gives the histology slice number.  The second column gives the blockface image file name.  You may need to add or remove blockface images.
  * Output: {{{blockface/mapping.txt}}}

 1. Run '''bprep''' to segment and transform the blockface images. The transformation is estimated to align the pre-microtome-reset images with the post-microtome-reset images (this can be switched off by passing ''splitIndex=-1'', one can also use this variable to pass the index of the slice before the microtome adjustment directly, default is to automatically find the slices that contain the largest difference in foreground masks between slices). Note that '''bprep''', requires segmented MR images ('''mprep''') as it resizes the blockface to be roughly the same size as the MR images. Check the cross-section images in '''[''subject'']/blockface/seg/vis'''.  Make sure the foreground/background segmentation is good.  Make sure there are no blockface images with ice on the top surface (this will show up as a bad segmentation). The command '''bprep''' is equivalent to the following commands:
 {{{
histo_register bcrop
histo_register vcross blockface/crop blockface/crop/vis/cross
histo_register bsegsimple
histo_register vcross blockface/seg blockface/seg/vis/cross
 }}}
 '''bcrop'''
  * Input path: {{{blockface/raw, mri/seg}}}.
  * Output path: {{{blockface/crop, blockface/crop/vis, blockface/roughseg}}}.
 '''bsegsimple'''
  * Input path: {{{blockface/crop}}}
  * Output path: {{{blockface/seg}}}

 1. Run '''hprep '''to segment foreground and background, split multiple samples and normalize the histology images (independent of all steps above). 
 Usually we have histo images at two wavelength (700 and 800). The output will be written in {{{histo/split}}} and is a color image where green is the 700 and red the 800 component. Furthermore, subdirectories are created for each wavelength, but these are not used in further processing at the moment. Instead the images in {{{histo/split}}} are read and the green channel is used for '''hreg''' below. The images can therefore be replaced with grayscale images if needed. The command '''hprep''' cannot be split into subcommands.
  * Input path: {{{histo/raw}}}
  * Output path: {{{histo/split}}}
 Check the images in '''[''subject'']/histo/split'''. Make sure the foreground/background segmentation is good and that the slice numbers correspond to the input data.  Make sure no slices are missing or conjoined. 

 1. Run '''breg''' to register the blockface volume with the MR volume. First the blockface images are normalized:
  * Input: {{{blockface/crop}}} and {{{blockface/seg}}} if exist,
  * Output: {{{blockface/entro}}}
 then linear registration:
  * Input: {{{blockface/crop, seg}}} and {{{entro, mri/seg}}} 
  * Output: {{{mri/regLin}}}
 then non-linear registration:
  * Input: {{{blockface}}} the same, {{{mri/regLin}}}
  * Output: {{{mri/reg}}}
 Check the boundary images in '''[''subject'']/mri/reg/vis'''.

 1. Run '''hreg [''N'']''' to register the histology with the MR volume, where '''''N''''' is the same value used and verifed with '''btable'''. The green channel of the images in {{{histo/split}}} is used for the histo images. 
  * Input: {{{histo/split, blockface/crop, mri/reg}}}
  * Output: {{{histo/reg}}}
 Check the boundary images in '''[''subject'']/histo/reg/vis'''. (Note: breg needs to run before hreg)

== Other commands ==
 * '''vrotate [''inputPath''] [''outputPath''] [''rotationAngleDegrees''] [''fillValue'']''': rotate a set of images by the specified angle (in [-180,180])
 * '''vread [''fileName''] [''outputPath''] [''xySwap''] [''xzSwap''] [''yzSwap''] [''xFlip''] [''yFlip''] [''zFlip''] [''autoScaleIntensities'']''': convert an '''mgz''' file into a set of images; the swap and flip arguments are boolean (specify 0 or 1), the intensity auto scale (default = true) should be set to 0 (=switch off) for label maps.
 * '''hfiber [''inputFile''] [''outputPrefix''] [''blurSigma'']''': compute a fiber orientation map from a histology image (generally Gallyas stained); the '''''blurSigma''''' parameter specifies the degree of orientation smoothing in pixels
 * '''cmdlist''' list commands
 * '''rvolsingle ''inputPath'' ''ouputVolume.mgz'' ''' create a volume from images in blockface space
 * '''rvol''' create registered volumes (in blockface space) for MR volumes (both linear and non-linear)
 * '''hvol''' create a volume from the histo slices 800nm (input {{{histo/split/gray800}}} , output {{{histo/splitVol.mgz}}})
 * '''hslice ''inputFile'' ''histo/splitVolMap.txt'' ''outputPath'' [''iscaling''] ''' split histo volume into images (hvol inverse), default no iscaling
 * '''hprojb ''inputPath'' ''outputPath'' ''' project histo images into blockface coords
 * '''mprojb ''inputPath'' ''outputPath'' [''dononlinear''] [''interpolation''] ''' project MR images into blockface coords (dononlinear: default 1 = non-linear, 0 = only linear) (interpolation: default 0 = nearest neighbor, 1 = tri-linear)


== Examples of Additional Features ==

=== Create Histo Volume for Labelling ===
{{{
histo_register hvol
}}}
will output a volume in histo/splitVol.mgz and a mapping file histo/splitVolMap.txt. You can now label the splitVol.mgh file. If you want to rotate it, only use 90 or 180 degree rotations or flips and remember to apply the inverse transform to the created label before mapping it to blockface space. To split a volume into images again (e.g. the histo label volume) you can use '''hslice'''.

=== Map Histo and Histo Label to Blockface ===
{{{
histo_register hslice histo/splitVol.mgz histo/splitVolMap.txt histo/splitFromVol 1
histo_register hslice histo/histolabel.mgz histo/splitVolMap.txt histo/labelFromVol
histo_register hprojb histo/splitFromVol histo/splitProj interpType=1
histo_register hprojb histo/labelFromVol histo/labelProj
}}}
will split the histo and label volume into images, then map both paths to blockface space. Intensity scaling is only switched on when slicing the histo volume, not for the label volume (4th argument to hslice). The interplation type is 'nearest neighbor' by default but can be set to 'linear' with {{{interpType=1}}}.

=== Map MRI and MRI Label to Blockface ===
{{{
histo_register vread mri/mrilabel.mgz mri/label 1 0 1 0 1 0 0
[delete extra MR label images]
histo_register mprojb mri/seg mri/segProj 1 1
histo_register mprojb mri/seg mri/segProjLin 0 1
histo_register mprojb mri/label mri/labelProj 1 0
histo_register mprojb mri/label mri/labelProjLin 0 0
histo_register rvolsingle mri/labelProj mri/labelProjVol.mgz
histo_register rvolsingle mri/segProj mri/segProjVol.mgz
}}}
will first split the mrilabel volume into images. If you deleted frames at the beginning or end previously (e.g. due to bad blockface photos), you need to remove the same blocks in the label. Then the seg and label are mapped to blockface space using non-linear (default, first parameter = 1) and only linear (0) projection. The second parameter specifies the interpolation method where 0 = nearest neighbor (default, should be used for label images) and 1 = tri-linear. Finally, ''rvolsingle'' create a 3D volume in blockface space from the selected directory.

Other HistoRegister related pages:
 * HistoPhoto - instructions on using the histology photography rig built by Peter Sand
 * HistoValidation - past samples used for validation
