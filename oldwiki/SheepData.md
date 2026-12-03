#acl SheepGroup:read,write,delete,revert All:
Since sheep MR data dramatically differ from human data, the automated human pipeline (using autorecon) cannot be used. This page describes several steps that can be useful to produce a surface representation of the ovine cortex.

----
= Data preprocessing (creation of orig.mgz) =
== Setup environment variables and create directory for your data ==
$DICOM_DIR and $SUBJECTS_DIR will respectively point to directories containing DICOM and FreeSurfer-reconstructed data for your subject:

{{{
setenv DICOM_DIR <directory containing DICOM data for your subject>
setenv SUBJECTS_DIR <directory containing your reconstructed data>
}}}
{{{
mkdir -p  $SUBJECTS_DIR/<your_subject>/mri/orig
}}}
 . Will create the directories FreeSurfer needs for writing its results.

== Conversion of DICOM to nifti format ==
DICOM data will be first converted to nifti (.nii) format using [[https://surfer.nmr.mgh.harvard.edu/fswiki/mri_convert|mri_convert]] and copied in the MRI/orig directory of your subject. If several 3D-T1 series were scanned to increase SNR (3 in this example), each of them will be converted:

{{{
mri_convert $DICOM_DIR/<T1_MPR_COR_002>/<SHEEP.002.0001.IMA> $SUBJECTS_DIR/<your_subject>/mri/orig/<002.nii>
mri_convert $DICOM_DIR/<T1_MPR_COR_003>/<SHEEP.003.0001.IMA> $SUBJECTS_DIR/<your_subject>/mri/orig/<003.nii>
mri_convert $DICOM_DIR/<T1_MPR_COR_004>/<SHEEP.004.0001.IMA> $SUBJECTS_DIR/<your_subject>/mri/orig/<004.nii>
}}}
 . $DICOM_DIR/<''T1_MPR_COR_???''>/<''SHEEP.???.0001.IMA''> is the first DICOM file for series #??? ; Adapt <''T1_MPR_COR_???''> and <''SHEEP.???.0001.IMA''> to your own data

{{{
ls $SUBJECTS_DIR/<your_subject>/mri/orig/

should show : 002.nii 003.nii 004.nii
}}}
== Motion correction and average (to skip if only one series is avalable) ==
The different series needs to be rigidly coregistered (using FSL's FLIRT) for motion-correction, and then averaged to increase SNR:

{{{
flirt -v -in $SUBJECTS_DIR/<your_subject>/mri/orig/<002> \
      -ref $SUBJECTS_DIR/<your_subject>/mri/orig/<003> \
      -out $SUBJECTS_DIR/<your_subject>/mri/orig/<002_onto_003>

flirt -v -in $SUBJECTS_DIR/<your_subject>/mri/orig/<004> \
      -ref $SUBJECTS_DIR/<your_subject>/mri/orig/<003> \
      -out $SUBJECTS_DIR/<your_subject>/mri/orig/<004_onto_003>
}}}
 . This will coregister series <002.nii> and <004.nii> onto the reference series <003.nii> and compress the output series (it may take a while).

The coregistered series (<002_onto_003.nii.gz>, <004_onto_003.nii.gz>) and the reference series (<003.nii>) will then be intensity averaged:

{{{
mri_average -noconform \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_onto_003.nii.gz> \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<004_onto_003.nii.gz> \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<003.nii> \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004.nii>
}}}
 . -no conform : prevents [[mri_average]] to interpolate data to 1mm^3 isotropic voxels. Since the sheep's brain only occupies a small part of the FOV, it is better to avoid this interpolation to keep the original submillimetric resolution (here 0.5mm)

 . -the last argument (<002_003_004.nii>) is the averaged series

 . -the other arguments are the series to be averaged

To check the coregistration and average:

{{{
freeview -v $SUBJECTS_DIR/<your_subject>/mri/orig/<002_onto_003.nii.gz> \
         -v $SUBJECTS_DIR/<your_subject>/mri/orig/<004_onto_003.nii.gz> \
         -v $SUBJECTS_DIR/<your_subject>/mri/orig/<003.nii> \
         -v $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004.nii>
}}}
 . This will load the 4 series in [[https://surfer.nmr.mgh.harvard.edu/fswiki/FreeviewGuide|freeview]]; navigate between them using ALT+C ; these series should be coregistered and the averaged one should have an increased SNR.

== Data reorientation ==
Animals are scanned on a ventral position, nose first in the scanner. This induces major changes in the orientation that needs to be fixed. You can use [[mri_convert]], or FT4MRI_Reorient that helps reorientation.

{{{
FT4MRI_Reorient $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004.nii>
}}}
 . This will open the averaged series in [[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] and messages will show up in the term window you ran the command ( /!\ it may be hidden by the [[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] window) :
  * ''Posterior (P) is actually (A,P,S,I,L,R) '': Check what the direction labeled "P" in''' '''''''[[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] '''corresponds to anatomically speaking ; type A, P, S, I, L, or R and ENTER''' ''''' ''

  * ''Inferior (I) is actually (A,P,S,I,L,R) :'' Check what the direction labeled "I" in''' [[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] '''corresponds to anatomically speaking ; type A, P, S, I, L, or R and ENTER

  * ''Left (L) is actually (A,P,S,I,L,R) : Check what the direction labeled "L" in [[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] ''corresponds to anatomically speaking ; type A, P, S, I, L, or R and ENTER.'' ''
   . (To make sure no R/L inversion occurs in the process it is wise to use an external landmark such as a vitamin E capsule attached to the right side of the animal's head)

  * Then press ENTER to write the output using the default name; close freeview

{{{
ls $SUBJECTS_DIR/<your_subject>/mri/orig/

should now show : 002.nii 002_003_004_IPL.nii 003.nii 004_onto_003.nii.gz 002_003_004.nii 002_onto_003.nii.gz 004.nii
}}}
 . <002_003_004_IPL.nii> is the reoriented series

== Data cropping ==
The sheep's brain occupies only a small part of the images. This step aims at cropping the volume to remove large part of extracranial structures.

{{{
freeview $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL.nii>
}}}
 . This should display the data with the correct orientation regarding information displayed on freeview windows.
  * In ''[[https://surfer.nmr.mgh.harvard.edu/fswiki/freeview|freeview]] ''interface, go to "Tool" menu, click on crop volum. This will show a yellow box you need to adapt in order to select the brain. Be careful to keep the olfative tract and bulbs.

''' {{attachment:keepbulbs.png}} '''

 * Save the cropped volume as: $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped.mgz>(the .mgz extension is default)

 * You can check the result by clicking "Reload the volume" in the "File" menu.

== Data conversion/interpolation ==
FreeSurfer needs 256x256x256 isotropic voxels. Since we want to keep the original image resolution, the voxel size won't be 1mm^3 as it is supposed to be for FreeSurfer pipeline.

{{{
mri_info $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped.mgz>
}}}
 . [[mri_info]] will return a bunch of information, including the original voxel size as it was defined for the acquisition :
  . For instance :  ''voxel sizes: 0.5000, 0.5000, 0.5000''

{{{
mri_convert -cm
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped.mgz> \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed.mgz>
}}}
 . Will get the minimum voxel size of the cropped volume (-cm option), and will interpolate this data to get a 256x256x256 matrix with isotropic voxels of this value. (alternatively, you may use -cs 0.5 (or whatever value output from mri_info) to force interpolation to this voxel size

{{{
mri_info $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed.mgz>
}}}
 . Will check the matrix and voxels sizes; for instance :
  . ''type: MGH''

  . ''dimensions: 256 x 256 x 256 ''

  . ''voxel sizes: 0.5000, 0.5000, 0.5000 ''

{{{
mri_convert -iis 1 -ijs 1 -iks 1 \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed.mgz> \
            $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed_1mmiso.mgz>
}}}
 . The Freesurfer pipeline asumes voxels are 1mm^3.  ^The -iis 1 -ijs 1 -iks 1 will force [[mri_convert]] to consider the voxel size is isotropic 1mm instead of 0.5mm^3^

{{{
mri_info $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed_1mmiso.mgz>
}}}
 . Will give the new voxel and matrix sizes ; for instance :
  . '' type: MGH''

  . ''dimensions: 256 x 256 x 256''

  . ''voxel sizes: 1.0000, 1.0000, 1.0000''

'''You have to remember that, after this step 1 mm displayed in''' FreeSurfer '''will in fact correspond to the value output from mri_info $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed.mgz> (0.5mm in this example. Length, areas and volumes measurements will need to be corrected accordingly. '''

{{{
cp $SUBJECTS_DIR/<your_subject>/mri/orig/<002_003_004_IPL_cropped_conformed_1mmiso.mgz> $SUBJECTS_DIR/<your_subject>/mri/orig.mgz
}}}
 . Will put the reformated data in the mri directory of your subject

----
= Intensity correction - Normalization - Skull stripping =
== Non-uniformity intensity correction ==
{{{
mri_nu_correct.mni --i $SUBJECTS_DIR/<your_subject>/mri/orig.mgz
                   --o $SUBJECTS_DIR/<your_subject>/mri/nu.mgz
                   --n 1
                   --proto-iters 150
                   --stop .0001
}}}
 . This step will correct intensity non-uniformity (ie, bias fields):
  . it will input $SUBJECTS_DIR/your_subject/mri/orig.mgz, correct non-uniformity, and output $SUBJECTS_DIR/your_subject/mri/nu.mgz
  . The default behavior of mri_nu_correct is to use 4 iterations, which is too much for these data (most of the basal ganglia diseapear after mri_normalize).

== White matter intensity normalization - step 1 ==
{{{
mri_normalize -g 1  $SUBJECTS_DIR/<your_subject>/mri/nu.mgz $SUBJECTS_DIR/<your_subject>/mri/T1.mgz
}}}
 . [[mri_normalize]] will input the non-uniformity corrected volume (nu.mgz) and output the T1.mgz volume, with white matter voxels value around 110.

 . A default value of 1 will be used as intensity/mm gradient.

== Brain mask creation ==
This step will extract voxels belonging to the brain.

{{{
mri_convert $SUBJECTS_DIR/<your_subject>/mri/orig.mgz $SUBJECTS_DIR/<your_subject>/mri/orig.nii
}}}
 . The next step will use [[https://surfer.nmr.mgh.harvard.edu/fswiki/BET|bet]], that only reads nifti format ; mri_convert will convert .mgz data to .nii

{{{
freeview -v $SUBJECTS_DIR/<your_subject>/mri/orig.nii
}}}
 . The default center used by bet to initiate brain extraction fails with this data and has to be maually speciifed. In Freeview put the cursor at the center of the brain : it is usually located at the superior aspect of the corpus callosum, at mid distance between anterior and posterior limits of the brain. In the info windows of freeview, read the coordinates of this point : they appear like this : ''"orig [127, 107, 135]"''.

{{{
bet $SUBJECTS_DIR/<your_subject>/mri/orig.nii \
    $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl.nii \
    -v -f 0.4 -g 0.0 -r 50 -m -c <X, Y, Z>
}}}
 . [[https://surfer.nmr.mgh.harvard.edu/fswiki/BET|bet]] will create a binary mask (brainmask.fsl_mask.nii.gz) from orig.nii. It will also create a grayscale brainmask.fsl.nii.gz image, which is the masked orig.nii volume.

 . -f     : fractional intensity threshold (0->1); default=0.5; smaller values give larger brain outline estimates

 . -g : vertical gradient in  fractional intensity threshold (-1->1); default=0; positive values  give larger brain outline at bottom, smaller at top

 . -r :    head radius (mm not voxels); initial surface sphere is set to half of this (you have to remember that this value in fact corresponds to 25 mm due to the change we made previously)
 . -m : creates binary mask
 . -c : coordinates of the center bet used (in mm) ; use here the values you got from the previous step (here : ''127, 107, 135)''

== Brain mask edition ==
brainmask.fsl_mask.nii.gz is not perfectly fitting the brain  and has to be edited using [[freeview]] (see this page for a complete command list.

/!\ this step is time consuming but makes the rest of the reconstruction/edittion way easier when it it properly performed

{{{
freeview -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz -v $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask.nii.gz:colormap=jet:outline=yes
}}}
 . Will display the T1 with the contour of the binary mask overlaid in red. Click the "Voxel Edit" icon, and in the "Voxel Edit" dialog box, set brush value to "1" and eraser value to "0".
 . Edit the mask (I.E. mto include missing brain (especially in frontal region), and to exclude extra-brain regions: skull base, hypophysis, optical tracts and chiasm, olfactive tracts, dura matter. Navigate between views to check the result.

{{attachment:mask_edition_hypophysis.png}}  ''Hypophysis''

{{attachment:Chiasm_edition.png}} ''Optical chiasm ''

{{attachment:olfactive_edition.png}} ''Olfactive tract ''

{{attachment:dura_edition.png}} ''Dura ''

{{attachment:skull_edition.png}} ''Skull base ''

 . Finally save your edited mask ("file" menu > "Save volume"

{{{
mri_morphology $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask.nii.gz \
               dilate 1 \
               $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask_dilated.nii.gz
}}}
 . This step is optional : it will create a dilated mask (brainmask.fsl_mask_dilated.nii.gz) to fill holes and include more voxels; /!\ It sometimes cancels your edit (especially for the dra which is quite thin)

{{{
If you used mri_morphology, then run :

mri_mask $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
         $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask_dilated.nii.gz \
         $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl.mgz
}}}
{{{
If you did not used mri_morphology, then run :

mri_mask $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
         $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask.nii.gz \
         $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl.mgz
}}}
 . Will use the created binary mask (brainmask.fsl_mask_dilated.nii.gz or brainmask.fsl_mask.nii.gz) to create a masked grayscale image (brainmask.fsl.mgz) from T1.mgz

{{{
cp $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl.mgz $SUBJECTS_DIR/<your_subject>/mri/brainmask.auto.mgz
cp $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl.mgz $SUBJECTS_DIR/<your_subject>/mri/brainmask.mgz
}}}
 . Will rename the masked volume according to FreeSurfer conventions (brainmask.mgz and brainmask.auto.mgz) will be latter used

== White matter intensity normalization - step 2 ==
{{{
mri_normalize -monkey \
              -MASK $SUBJECTS_DIR/<your_subject>/mri/brainmask.fsl_mask_dilated.nii.gz \  (or brainmask.fsl_mask.nii.gz)
              $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
              $SUBJECTS_DIR/<your_subject>/mri/brain.mgz
}}}
 . This step will run a new normalization of white matter in the T1.mgz volume. This normalization will be limited to the dilated mask (brainmask.fsl_mask_dilated.nii.gz), i.e. excluding the non-brain structures) -monkey: turns off 1d normalization, sets num_3d_iter=1
 .
----
= Segmentation - Surfaces creation =
== White matter Segmentation ==
{{{
mri_segment -v $SUBJECTS_DIR/<your_subject>/mri/brain.mgz $SUBJECTS_DIR/<your_subject>/mri/wm.mgz
}}}
 . Will segment the white matter from the grey matter

== Cutting planes ==
Due to the lack of Talairach registration, the automated tools for cutting the corpus callosum and to remove the brain stem do not work.

{{{
freeview -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz -v $SUBJECTS_DIR/<your_subject>/mri/wm.mgz:colormap=lut
}}}
 . Will display the T1.mgz volume with the wm volume overlaid on it using LUT colortable (it helps to differentiate both layers)
 . '''For the corpus callosum : '''
  * Select a point on the body of the corpus callosum on the midline.
  * Note the coordinates that are displayed in the bottom window (for instance ''<T1   84     [129, 114, 137]>'')

{{attachment:callosal_plane.png}}

 . '''Diencephalon-Telencephalon disconnection'''
  * [[mri_fill]] normally uses an horizontal plane to split the telencephalon from the diencephalon. Due to the orientation of the brainstem, such an horizontal plane is not convenient for sheep's brain. Then, you have to manually create a disconnection between the telencephalon end mesencéphalon.

  * In freeview open the voxel edit interface. '''Make sure the selected volume is wm.mgz, and that "Recon Editing" box is selected. This should set " Eraser value"  to 1,   "Brush value" to 255. Otherwise your edits won't be considered in the next steps.'''

  * Select 3 coronal slices where the mesencephalon is not connected to the surrounding structures.
  * "Erase" the mesencephalon on these slices. In fact it will turn the voxels value to 1, which is displayed in light blue
  * Save the edited wm.mgz volume; quit freeview

{{attachment:mesencephalon_plane.png}}

== White matter fill ==
This step splits both hemispheres, erases the brainstem and cerebellum, and fills wm voxel with 127 value for right hemisphere, and 255 for the left.

{{{
mri_fill -CV <X Y Z> \
         $SUBJECTS_DIR/<your_subject>/mri/wm.mgz \
         $SUBJECTS_DIR/<your_subject>/mri/filled.mgz
}}}
 . Will split both hemispheres using the midsagittal cutting plane running through the corpus callosum.
 (<X,Y,Z> have to be replaced by the corpus callosum coordinates you got in the previous step. [[mri_fill]] will fill contiguous voxels in wm.mgz and produce the filled.mgz volume.

{{{
freeview -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz -v $SUBJECTS_DIR/<your_subject>/mri/filled.mgz:colormap=lut
}}}
 . Will display the filled.mgz volume onto the T1.mgz volume. Normally : the white matter should be displayed with 2 different colors on both hemispheres, and the brainstem and cerebellum shouldn't be included in the filled.mgz volume. If this is not the case, you have to go back to "Cutting planes" to edit again the wm.mgz. If the cerebellum is still present, make sure no connection persists between the cerebellum and supratentorial structures. If necessary, "erase" the corresponding voxels of the cerebellum (turn their value to 1).

== Surfaces creation and edition - first step ==
{{{
recon-all -autorecon2-wm -subjid <your_subject> -noaseg -cc-crs <X, Y, Z>
}}}
 . With X, Y, Z, the coordinates you got for the corpus callosum
 . Will rerun the fill step and generate surfaces in <your_subject>/surf directory : ?h.white, ?h.pial and ?h.inflated

{{{
freeview -f $SUBJECTS_DIR/<your_subject>/surf/lh.white -f $SUBJECTS_DIR/<your_subject>/surf/rh.white \
         -f $SUBJECTS_DIR/<your_subject>/surf/lh.pial:edgecolor=red  $SUBJECTS_DIR/<your_subject>/surf/rh.pial:edgecolor=red \
         -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
         -v $SUBJECTS_DIR/<your_subject>/mri/wm.mgz:colormap=lut \
}}}
 . Will display the T1.mgz volume with the wm.mgz volume overlaid, and the white (yellow) and pial (red) surfaces for both hemispheres. You need to check the quality of thge surfaces and correct problems. Edit the wm.mgz surface to correct topological defaults in the created surfaces.
  * '''''Fill the ventricles'''''. Usually the ventricles are lined by white and pial surfaces due to places with very thin cortex. To fix this, you need to fill the ventricles. Tip : use coronal slices ; on the voxel edit freeview toolbox check the reconedit box, "Reference T1", "Only draw on pixel in the range 1 to 65" (to be adapted to fit intensities of the ventricles) ; "Do not draw on pixels in the range of 100 to 255" (will preserve white matter).
  * Fill the '''hippocampus and basal ganglia''', especially close to the ventricles.

{{attachment:ventricles.png}}

 * '''''If necessary : remove the remaining optical tract and chiasm, the olfactive tract'''''...Careful check that no dura mater is included in the cortex. If this is the case you will have to run again the steps under "Brain mask edition" to edit the brainmask.fsl_mask.nii.gz. You won't have to run again the ''"White matter intensity normalization - step 2", "''''White matter Segmentation", "''''Cutting planes",'''' "White matter fill"'''''''' steps : recon-all will do that for you '''

 . '''When you are done with your edit, run again : '''

{{{
freeview -f $SUBJECTS_DIR/<your_subject>/surf/lh.white -f $SUBJECTS_DIR/<your_subject>/surf/rh.white \
         -f $SUBJECTS_DIR/<your_subject>/surf/lh.pial:edgecolor=red  $SUBJECTS_DIR/<your_subject>/surf/rh.pial:edgecolor=red \
         -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
         -v $SUBJECTS_DIR/<your_subject>/mri/wm.mgz:colormap=lut
}}}
 . '''And check the resulting surfaces again. Repeat these 2 steps until surfaces look fine. '''
 .
= Surfaces creation and edition - second step =
 . The   reconstructed ?h.white surfaces reconstructed by the previous command usually cross the midline.
 . This is normally corrected in a second step of surfaces creation which is included in the autorecon3 step in the regular pipeline. This step uses mris_make_surfaces and an anatomical prior given by the cortical parcellation (?h.aparc.annot) to avoid this midline crossing problem.
 . ''' {{attachment:midline-crossing.png}} '''
 . Since no automated cortical parcellation is performed, ?h.aparc.annot is missing, and mris_make_surfaces has to be run with the ''-noaparc'' option.
 . You will instead provide an anatomical prior using the ''-aseg'' option followed by a volume in which the surface creation will be limited.
 . . - '''For the right hemisphere''',
 . {{{
mris_make_surfaces -mgz -noaparc \
                   -aseg filled \
                   -T1 brain.finalsurfs \
                   <your_subject> rh
}}}
 . Right surfaces (rh.pial, rh.white) will be created for <your_subject> from the brain.finalsurfs.mgz volume. This process will use the filled.mgz volume as a prior : voxels of the right hemisphere, that have a value previously set to 127 by  mri_fill will be the only ones to be considered to create theses right surfaces.
 . . '''-For the left hemisphere,<<BR>>'''
 . Voxels of the left hemisphere have a value of 255 in the filled.mgz volume. They first need to be set to 127 to constrain surface creation into the left hemisphere.
 . {{{
mri_binarize --min 127 --max 127 --binval 254 \
             --merge $SUBJECTS_DIR/<your_subject>/mri/filled.mgz \
             --i $SUBJECTS_DIR/<your_subject>/mri/filled.mgz \
             --o $SUBJECTS_DIR/<your_subject>/mri/filled.tmp.mg
}}}
 . This will create filled.tmp.mgz a copy of the filled.mgz volume in which values of voxels will be turned to 254 for the rh, and remain to 255 for the lh
 . {{{
mri_binarize --min 255 --max 255 --binval 127 \
             --merge $SUBJECTS_DIR/<your_subject>/mri/filled.tmp.mgz \
             --i $SUBJECTS_DIR/<your_subject>/mri/filled.tmp.mgz \
             --o $SUBJECTS_DIR/<your_subject>/mri/filled.tmp2.mgz \
}}}
 . This will create filled.tmp2.mgz a copy of the filled.tmp.mgz volume in which  values of voxels will be turned to 127 for the lh, and remain to 254  for the rh
 . {{{
mri_binarize --min 254 --max 254 --binval 255 \
             --merge $SUBJECTS_DIR/<your_subject>/mri/filled.tmp2.mgz \
             --i $SUBJECTS_DIR/<your_subject>/mri/filled.tmp2.mgz \
             --o $SUBJECTS_DIR/<your_subject>/mri/filled.flipped.mgz
}}}
 . This will create filled.flipped.mgz a copy of the filled.tmp2.mgz volume in which  values of voxels will be turned to 255 for the rh, and remain to 127  for the rh
 . {{{
rm -f filled.tmp.mgz filled.tmp2.mgz
}}}
 . Will remove the temporary files
 {{{
mris_make_surfaces -mgz -noaparc \
                   -aseg filled.flipped \
                   -T1 brain.finalsurfs \
                   <your_subject> lh
}}}
 . Left surfaces (rh.pial, rh.white) will be created for <your_subject> from the brain.finalsurfs.mgz volume. This process will use  the filled.flipped.mgz volume as a prior : voxels of the left hemisphere, that  have a value set to 127 by  the previous steps will be the only ones to  be considered to create theses left surfaces.

 . '''When you are done, run again : '''

{{{
freeview -f $SUBJECTS_DIR/<your_subject>/surf/lh.white -f $SUBJECTS_DIR/<your_subject>/surf/rh.white \
         -f $SUBJECTS_DIR/<your_subject>/surf/lh.pial:edgecolor=red  $SUBJECTS_DIR/<your_subject>/surf/rh.pial:edgecolor=red \
         -v $SUBJECTS_DIR/<your_subject>/mri/T1.mgz \
         -v $SUBJECTS_DIR/<your_subject>/mri/wm.mgz:colormap=lut
}}}
 . '''The pial surfaces shoudln't cross the midline anymore.'''

 . .  .

----
''' '''

= Tips & Limitations =
== What is not reconstructed ==
'''Due to their histological organization (no whitematter underlying grey),  the olfactive tract and hyppocampus/amygdaloïd complex are not included in the surface model. '''

''' {{attachment:hippocampus.png}} '''

== "?h.white" surfaces crossing the midline ==
recon-all -autorecon2-wm creates the sufac

'''''Contact information: christophe.destrieux@univ-tours.fr '' '''
