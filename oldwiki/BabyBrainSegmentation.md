#acl BabyBrainGroup:admin,read,write,delete,revert RonnyPreciado:read All:
= Infant Brain Segmentation Manual using FreeView =
== Table of Contents ==
 1. Contributors
 1. Introduction to the Infant Brain T1 Image
 1. Data Preparation
  * Converting to .mgz file format
  * Brain Reorientation
 1. Technical Guide
  * General Methods & Tools
  * Radiologic Convention
  * FreeSurfer Wiki – FreeView Guide website
  * Viewing Tips
   * Smoothing & Upsampling
   * Adjusting Screen Contrast
   * Outline View & Opacity
   * ''Partial Volume Effect''
   * Jet & Heat
   * Filter
 1. Segmentation Protocol
  * Third Ventricle and Transverse Cerebral Fissure
  * Cavum Septum Pellucidum (5th Ventricle) -- Should these fall under “ventricular system”?
  * Ventricular system
  * Lateral Ventricles
  * Inferior Lateral Ventricles
  * Fourth Ventricle
  * (Deep Central Gray Nuclei (DCG)) -- Shouldn’t this be sub-heading? Includes the following or are there more nuclei not listed?
  * Thalamus
  * Hippocampus
  * Amygdala
  * Caudate
  * Putamen
  * ''Nucleus Accumbens (?)''
  * Globus Pallidus -- ''Filter?''

+Caudate, Putamen & Nucleus accumbens should be segmented together because adjacent  +Putamen & Globus pallidus after because adjacent

 * Ventral Diencephalon (?)
 * ''Corpus Callosum (?) -- Should we segment these?''
 * Cerebral Hemisphere
 * Cerebral Cortex
  * Optic Pathway
  * Sulci -- Segmented as one?
  * Cerebral White Matter

  * Brainstem
  * Cerebellum (Cerebellar Hemisphere, Vermis)
  * Cerebellar White Matter

 * Data Analysis
  * Attaining a Voxel/Volume
  * Count Inter and Intra-rater Reliability Measurement
  * Creating/Viewing 3D Models

== Contributors: ==
 * Danielle Sliva
 * Katyucia Macedo Rodrigues
 * Myong-sun Choe
 * Lilla Zöllei

== Introduction to the Infant Brain T1 MR Image ==
Radiologists refer to “colors” as signal intensity. Bright or “white” voxels are referred to as “high intensity” and dark or “black” voxels are referred to as “low intensity”.

A T1 MR image of the infant brain looks very different from the adult brain. This is mainly because most of the process of myelination occurs from term until about 2 years of age. Mature myelin has a high signal intensity on T1 MR images, and mature white matter has a much higher myelin content than gray matter. Therefore, in the T1 MR image of a normal adult brain, the myelinated white matter has high signal intensity (appears white) and the mostly unmyelinated gray matter has a much lower signal intensity (appears gray). Cerebrospinal fluid and blood have the lowest signal intensity (appear black).

{{attachment:1contrast.png}}

In the neonatal brain, the white matter is mostly unmyelinated (with the exception of some areas, such as the periolandic area) and the free water content is increased relative to the adult, which cause the white matter to have a lower signal intensity than the gray matter. This is why the white matter appears “gray” and the gray matter appears “white”- opposite that of the adult brain.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_03_Image_0001.jpg}}

Neonate

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_03_Image_0002.jpg}}

3 months

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_03_Image_0003.jpg}}

6 months

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_03_Image_0004.jpg}}

12 months

As the process of myelination is ongoing, changing tissue properties and, thus, signal intensities of the white matter make it difficult to differentiate white and gray matter structures by eye. However, myelination progresses in a predictable spatiotemporal pattern (See Griffiths et al. 2010, page 157), and by the time a fetus reaches term age, the corticospinal tract, ventrolateral thalamus, pallidum and dorsal brainstem should be partially myelinated.

Other characteristics of the infant brain that differ with respect to the adult on T1 MR images include the ongoing process of gyral formation and brain size.

*Why is gyral formation important/basic gyri intro

The size of the infant brain is much smaller than that of the adult, resulting in a low signal to noise ratio. This makes the image appear blurry, or of lower quality or resolution than that of the adult.

== Pre-processing ==
=== Converting to .mgz Format ===
Before you can open your brain image in FreeView, you should convert the image file from DICOM (.dcm) format to .mgz, FreeSurfer's own file format. The following command will perform this operation:

mri_convert dcmlocation/file.dcm mgzlocation/mgzname.mgz

For example:

mri_convert /my_dcm_dir/0-000004-000001.dcm /my_mgz_dir/mri.mgz

=== Reorientation ===
When an MRI image is acquired, the patient's head is frequently tilted, causing the image to be tilted as well. In order to analyze brain anatomy in standard radiologic orientation, it is important to reorient the brain image in a consistent way. There are three ways reorientation can be carried out: Manual reorientation into Talairach space, Manual Reorientation, Automatic Tilt correction along Left-Right plane.

(1) Manual Reorientation into Talairach space using AC-PC landmarks

This reorientation is carried out relative to three specific landmarks in the brain- the anterior commisure (AC), posterior commisure (PC) and inter-hemispheric fissure. Commisural fibers connect areas on the right and left hemispheres of the brain, and the inter-hemispheric fissure is the dividing line between the two hemispheres. You will align the brain along two planes- the AC-PC line, and that of the inter-hemispheric fissure.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_05_Image_0001.jpg}}            {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_05_Image_0003.jpg}}         {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_05_Image_0002.jpg}}

Before reorientation

To carry out the Talairach reorientation in FreeView, go to Tools → Transform Volume... →OK. Then choose Rotate → Use Landmarks.

Set your coordinate axes to P → A (posterior to anterior) and I → S (inferior to superior)

Landmark #1 will be the PC, and #2 will be the AC. Landmark #3 will be the inferior end of the interhemispheric fissure, and #4 will be the superior end. You must click 'pick' next to each color box before you place the landmark and then click 'pick' again after placing it to unselect that color and move on to the next one.

The Sample Method should be ""Trilinear"".

The PC is identified most easily on the most medial slice in the sagittal plane. It is a bright white structure (on T1) located directly above the midbrain. Place the landmark on the anterior tip of the PC in the sagittal plane.

 . {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0002.jpg}}                 {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0001.jpg}}           {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0003.jpg}}

The AC is more difficult to locate. Place the crosshair on the anterior tip of the PC and then switch to the coronal view. Scroll in the anterior direction about 20-25 slices until you see a bright strip of white matter bisect the third ventricle.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0007.jpg}}           {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0004.jpg}}

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0005.jpg}}           {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_06_Image_0006.jpg}}

Place the crosshair on this bright spot and check the axial view.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0003.jpg}}              {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0001.jpg}} {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0002.jpg}}

This is what the AC looks like in the sagittal view.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0004.jpg}}    {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0005.jpg}}   {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0006.jpg}}

The AC may not be so obvious in neonate and young infant brain images (0-6 months) due to lack of myelination. If you have difficulty locating the AC, find the last coronal slice of the third ventricle (proceeding in the anterior direction) and look for a bright white horizontal line to hint where the high-intensity commisural fibers should be. Take the AC on the following slice, where the third ventricle “opens up” and disappears.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0007.jpg}}    {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0008.jpg}}     {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_07_Image_0009.jpg}}

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0001.jpg}}   {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0002.jpg}}   {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0003.jpg}}

On the same coronal slice, locate the inter-hemispheric fissure that separates the right and left hemispheres. Place the third landmark at the inferior pole, just above the bright white optic chiasm. Place the final landmark at the superior pole, as evenly as possible between the right and left hemispheres.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0004.jpg}}  {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0005.jpg}}

Finally, simply click 'apply' and observe the reorientation. Check to make sure it is aligned properly. If you brain image becomes flipped, you may have accidentally switched the directions of the landmarks (i.e.: placed the landmarks A → P or I → S).

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0006.jpg}}    {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0007.jpg}}     {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_08_Image_0008.jpg}}

After Reorientation

If you are satisfied with the reorientation, click 'Save volume as' which is going to let you save the resampled volume. Also, do not forget to save the registration matrix that corresponds to this transform. Click on 'Save reg...' and enter a name for the registration matrix. That will allow you in the future to apply the same transform to any other related volume or to get back to the original space using the inverse of this matrix.

'''(2) Manual Reorientation'''

To carry out manual reorientation in FreeView, go to Tools → Transform Volume... →OK. Then choose the fitting Rotate, Translate and Scale parameters (by having the Manual option set on the Rotate tab). Using this reorientation strategy, one can align the analyzed brain to another acquisition or just a non-predefined coordinate space.

(3) Automatic Tilt correction along Left-Right plane

mri_reorient_LR.csh --i inputvolume.mgz --o reorientedvolume.mgz

This script corrects for a tilt about the plane separating the left and right hemispheres. It does not correct for a "head nodding" tilt.

== Technical Guide ==
=== General methods and tools ===
FreeView is comprised of drawing and visualizing tools that are intended to help the user manually segment, or outline, brain structures in 3 planes. During this process, the segmenter gives each voxel (think of a 3D pixel) in the image a label that corresponds to the structure to which it belongs. For instance, the voxels that cumulatively make up the right hippocampus are assigned the label # 53, which appears yellow. Voxels that are not assigned a label, such as the cerebrospinal fluid and dura mater surrounding the brain, retain the default label # 0 (“Unknown”). The main tools used for assigning voxels (or “drawing”) are the Freehand and Contour tools.

The ''"Freehand"'' tool is used to outline structures that must be drawn by hand by adding or deleting individual voxels. This tool is generally used for structures that have similar intensity values as bordering tissue. It is helpful to manually draw the outline of a structure using this tool, and then fill it in the outline using the Fill button.

The ''Intensity Contour'' tool is used to estimate borders between areas of varying intensity. It is most useful for drawing borders between tissue types with high contrast, such as gray or white matter and cerebrospinal fluid. Specifically, this tool works well to highlight the exterior border of the cerebral hemispheres and lateral ventricles. The contour tool does not label voxels, it simply guesses an outline based on the intensity of the surrounding voxels. Edit the contour outline so that it creates a closed loop, and then hold down the shift button and left click inside it in order to fill the outline with the proper label. Do not try to fill in a contour outline with the normal Fill button- it will not recognize the  outline and will fill in the entire screen.

The ''Polyline'' and ''Live Wire'' tools are also available to use for segmentation. These tools connect points chosen by the segmenter, with either a straight (Polyline) or curved (Live Wire) line.

=== Radiologic Convention ===
Segmentation can be carried out in three distinct planes simultaneously. Therefore, the segmenter can utilize the plane in which each individual structure is best viewed.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_11_Image_0001.jpg}}

Radiologic convention defines the “right” and “left” hemispheres and brain structures as that of the patient, not the segmenter. Therefore, right and left designations should be opposite that of the segmenter’s own. Imagine that you are looking at the face of the patient in the coronal plane. Superior indicates something that is located towards the top of the head, while inferior is towards the bottom (towards the neck). Medial refers to the brain’s midline, while lateral refers to the right and left poles (towards the ears).

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_11_Image_0002.jpg}}    {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_11_Image_0003.jpg}}    {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_11_Image_0004.jpg}}

Some anatomic structures have clearly defined borders that result from high signal intensity contrast with adjacent structures. For example, the signal intensity transition at the brain-cerebrospinal fluid interface is usually obvious. However, borders between other structures can also be relatively indistinguishable due to either a blurry signal transition, or because the structures have similar signal intensities on T1 weighted-images.

This is particularly true of partially myelinated brains. In this case, a predefined algorithm based on anatomical landmarks is preferentially used. *Explain this a little more

=== FreeSurfer Wiki - FreeView Guide ===
For a detailed description about the usage and technical aspects of our visualization and segmentation tool FreeView, see the FreeView guide on the FreeSurfer Wiki page-

http://surfer.nmr.mgh.harvard.edu/fswiki/FreeviewGuide

=== Viewing Tips ===
==== Smoothing & Upsampling ====
This is the very first thing you should do after opening FreeView. Highlight your raw volume and click “Smooth display” + “Upsample display” in the left-hand column. This will make your raw data appear smoother and less “pixellated”.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_12_Image_0001.jpg}}

Unsmoothed, not upsampled

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_12_Image_0002.jpg}}

Smoothed & upsampled

==== Adjusting Screen Contrast ====
You should frequently adjust the screen contrast in order to attain an optimal viewing contrast for the tissue type you are focusing on. For example, you may want to increase the screen contrast in order to better visualize the subtle border between the putamen and globus pallidus, but should decrease the contrast when segmenting the lateral ventricles and cerebral exterior in order to avoid under-representing brain tissue relative to cerebrospinal fluid.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_13_Image_0001.jpg}}

High Contrast

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_13_Image_0002.jpg}}

Low Contrast

To adjust the contrast, hold down the shift button + right click and drag the mouse. Try dragging the mouse in a clockwise circular motion. You can also manually adjust the contrast by changing the “Window”, “Level”, “Min” and “Max” values associated with your grayscale raw data volume (left-hand column).

If you prefer to keep the screen intensity consistent across subjects for reliability purposes, carefully choose an appropriate contrast and record the corresponding Window Level values mentioned above. Then, simply use the same values for each subject. However, be aware that although your segmentation will be more reliable, you may be sacrificing accuracy because it is likely that you will be inhibiting your ability to visualize some structural borders. It may be preferable to identify a unique optimal screen contrast for each individual structure, but this may decrease overall segmentation speed.

'''Outline View & Opacity'''

There are three different viewing options available to visualize your segmentation. The default viewing option shows your full segmentation, with each labeled voxel fully represented by the color associated with the label. This is useful in the 3D and isosurface in 3D views. However, you will not be able to see the raw intensity of each voxel in your grayscale volume when they are “covered up” with a label.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_14_Image_0001.jpg}}

Full outline

The other viewing options allow you to see your segmentation and the grayscale raw volume underneath at the same time. You should use one of these viewing options while you are segmenting. You can view the outlines of your segmentation by choosing the “Show label outline only” option in the left-hand column, or by pressing Alt+L. Or, alternatively, you can change the opacity of your segmentation in order to view both volumes at once by decreasing the opacity level in the left-hand column.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_14_Image_0002.jpg}}

Outline View

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_14_Image_0003.jpg}}

Opacity at 20%

==== Partial Volume Effect ====
*See http://www.cma.mgh.harvard.edu/seg/auto_f/prob_f/partial_voluming.html

==== Jet & Heat ====
Jet and Heat provide different color maps for your segmentation volume. This is especially useful when segmenting the right and left sides of a corresponding structure. In the Label outline Color map, the colors of the labels of the right and left sides of most structures are the same. If you switch to the Jet or Heat Color Maps you can customize the Min and Max threshold values in order to change the colors of your labels. Play around with the Min and Max values until the right and left structure labels are different colors. Then you can switch back and forth to the Color map if you need to see the numbers associated your labels. This is especially helpful for structures that touch at the midline, such as the cerebral hemispheres and thalamus.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_15_Image_0001.jpg}}

Jet Color map with Min = 0.425 & Max = 51.425

==== Filter ====
The filter tool helps visualize borders between adjacent structures of similar intensity by highlighting the border. Keep in mind that the actual border is somewhere inside the high intensity border generated by the filter. This tool is especially useful to assist with visualization of the putamen and globus pallidus in not-fully myelinated brains. To use the tool, keep one copy of your original raw volume open and open a second copy, so you can switch back and forth easily later. Highlight the second copy and choose the following- Tools → Volume filter → Sobel

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_15_Image_0002.jpg}}

Sobel filter showing the putamen & globus pallidus  (manually highlighted in blue and red)

=== Segmentation Protocol ===
== The  Ventricular System ==
 . The ventricular system is composed of four irregular interconnected cavities lined with ependyma and filled by cerebral spinal fluid (CSF).The largest cavities of the ventricular system are the lateral ventricles, situated in the medial inferior portion of each cerebral hemisphere. They are almost completely separated from each other, having only an indirect communication through to the interventricular foramen that communicates the lateral ventricles and the third ventricle.

== Thalamus ==
The following instructions detail segmentation of the thalamus in the coronal view. Use the sagittal and axial planes to simultaneously check your segmentation if any borders are unclear in the coronal plane.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_16_Image_0001.jpg}}

Thalamus in sagittal plane

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_16_Image_0002.jpg}}

Thalamus & internal capsule in Axial plane

In the most posterior coronal slices where the thalamus is visible, it will appear to be the shape of a sideways egg resting directly upon the hippocampus.

-The inferior border of the thalamus and superior border of the hippocampus should be touching.

-The superior border of the thalamus should touch the inferior medial border of the lateral ventricle.

-The lateral border of the thalamus is defined by the white matter of the internal capsule. This is easy to see in the adult or fully myelinated brain, but more difficult in the neonate and infant. Fortunately, the internal capsule is one of the very first areas of the cortex to become myelinated, so even in the neonate a thin strip of high intensity voxels should be visible to indicate this border.

-The medial border is CSF.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_17_Image_0001.jpg}}

"*CMA convention that thalamus always touches lateral ventricle when caudate is present  keep this convention? "

As you move anteriorly to the more medial coronal slices, the thalamus retains an egg shape, but begins to sit upright, and becomes separated from the hippocampus. The CSF will disappear and the right and left thalami will touch each other on the brain’s midline. The thalamus will be largest in size in the most medial slices, and then will begin to become smaller as the VDC grows larger.

-When the thalamus becomes separated from the hippocampus, the medial inferior border becomes brainstem, and the lateral inferior border becomes white matter (internal capsule). Ventral diencephalon (VDC) will be present in the space between the thalamus and hippocampus. You should be able to see the white matter border well in the adult and older infant brain, but it will be difficult to distinguish in the neonate and young infant. In this case, follow the border of the internal capsule as well as you can while retaining the same egg shape.

-As you move more anteriorly, you will begin to see *what nuclei appear inferior to the thalamus.

-The superior and lateral borders remain the same (lateral ventricle and internal capsule). The thalamus should also touch the caudate nucleus on it’s lateral superior portion.

-As the third ventricle appears, the inferior medial border becomes 3rd ventricle while the superior medial border remains to be CSF. As you proceed, the right and left thalami will border each other medially as the CSF and third ventricle become smaller.

 . {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_18_Image_0001.jpg}}   {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_18_Image_0002.jpg}}

As you move to the most anterior slices where the thalamus is visible, it grows smaller and smaller. The right and left thalami begin to take the shape of a heart and appear to be elongated as the lateral borders close in. Eventually the VDC will disappear, and the thalamus will disappear a couple slices later.

-The inferior border remains to be VDC. Make sure that the thalamus retains an oval shape that simply sits upon the VDC.

-The superior and lateral borders remain the same (lateral ventricle, caudate nucleus and internal capsule).

-The medial borders remain the same (CSF, thalami, 3rd ventricle) as the CSF becomes smaller and the third ventricle elongates. There should not be any voxels of cortex in between the thalamus and third ventricle, so make sure they are touching.

-You should not have any thalamus once the optic chiasm and third ventricle disappear.

{{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_18_Image_0003.jpg}}   {{attachment:Figure_Infant_Brain_Seg_Manual_Danielle_Page_18_Image_0004.jpg}}

Quickly check your final segmentation in the sagittal and axial planes. Do not make the mistake of over-editing in these planes, because you will ruin your coronal segmentation.

=== Hippocampus & Amygdala ===
Begin finding the hippocampus by identifying the temporal horn of the lateral ventricle in a medial coronal slice. The hippocampus will appear as a circular subcortical gray matter structure with medium intensity. Place the crosshair in this gray area and switch to the sagittal view. The sagittal plane is best for outlining the hippocampus, but our approach will incorporate the sagittal and axial planes.

Begin by segmenting as much hippocampus as possible in the sagittal plane. Although the borders of the hippocampus should be relatively straight-forward in a fully-myelinated brain, the inferior border of the hippocampus in the sagittal plane is difficult to identify in the infant. In the neonate, the hippocampus will have a brighter intensity that that of the unmyelinated white matter- opposite that of the adult.

In the medial sagittal plane, the anterior portion of the hippocampus is called the ''head of the hippocampus'' and the lateral portion is called the ''tail of the hippocampus''.

 . -The anterior border is the temporal horn of the lateral ventricle. Take special note that the head of the hippocampus also borders the amygdala anteriorly.

 . -The posterior border is the lateral ventricle. The tail of the hippocampus should always be touching the lateral ventricle(?).  *       The inferior border is white matter. In the myelinating brain, this border will be unclear. Increase the screen contrast and try to see the low intensity border of the hippocampus and unmyelinated white matter. Switching back to the coronal view might help.

In the coronal view, retain a smooth curve as the inferior border of the hippocampus. The hippocampus should touch the brain’s exterior on it’s superior medial side, but there should be some cortex medial and inferior to the hippocampus in the coronal view.

 . -A thin strip of white matter called the ''fimbria'' will make up the lateral superior border in the most medial coronal slices. The inferior lateral ventricle and pockets of CSF will make up the rest of the superior border. The hippocampus should rest just underneath the CSF where the brainstem and cortex meet.  *

 . -The lateral/lateral superior border is inferior lateral ventricle. Imagine a gently curved line between the inferior lateral ventricle and VSF indentation where the brainstem and cortex meet. Make sure to retain the round shape of the hippocampus.

As you move anteriorly in the coronal view, the hippocampus will appear to move in the superior direction until it sits directly underneath the thalamus.

 . -The superior border becomes thalamus

 . -The lateral and inferior borders remains the same (inferior lateral ventricle and white matter)

 . -The superior and inferior medial borders remain the same (CSF and gray matter)

As you continue to move anteriorly in the coronal view, the thalamus disappears. When this happens, the hippocampus should be touching the lateral ventricle.

 . -The entire lateral border will be lateral ventricle

 . -The inferior and superior borders are white matter

 . -The hippocampus should continue to touch the exterior of the cortex while the white matter of the right and left hemispheres is connected. Once the hemispheres separate and the white matter is no longer connected, the hippocampus no longer touches the exterior and is instead bordered medially by white matter.

 . -The hippocampus becomes very small and retains a sideways oval shape right before it disappears.

Returning to a medial coronal slice and moving in the anterior direction, the amygdala begins to appear as the superior border of the hippocampus. Return to the sagittal view and recall the CSF pocket bordering the anterior side of the head of the hippocampus. Draw a few voxels of amygdala on the anterior side of these CSF pockets, in as many slices as you can. Return to the coronal view and use these voxels of amygdala as the superior border of the hippocampus. Extend the line of amygdala voxels in a slightly superior medial direction.

 . -The inferior border of amygdala will be hippocampus

 . -The superior lateral border will be gray matter and inferior lateral border will be inferior lateral ventricle.

 . -The superior medial border will be VDC and small pockets of CSF, and the inferior medial border will be CSF. The amygdala will rest under the VDC. There is a small pocket of CSF that comes between these structures, and it may or may not be visible in all brains/slices. Sharply increase the screen contrast to see the CSF pocket.

As you proceed in the anterior direction, the hippocampus continues to become smaller as the amygdala increases in size. The two together retain a round shape. Make sure that there is a small bit of gray matter resting between the inferior lateral portion of the hippocampus or amygdala and CSF, while the superior medial portion of the hippocampus or amygdala should reach the exterior and border CSF. Eventually the hippocampus will disappear and the amygdala will appear to be a sideways oval shape (the hippocampus and amygdala together should make a circular shape).

 . -The lateral border remains the inferior lateral ventricle

 . -The medial border is CSF

 . -White matter should make up the lateral inferior border, while gray matter should make up the medial inferior border (the white matter should be “tucked under” the amygdala).

 . -The lateral superior border should be white matter, and the medial superior border will be white matter and a pocket of CSF.

The last, most anterior slice of amygdala should not touch the exterior. Instead, it should be circular in shape. *CMA convention- do we need it?

=== Caudate ===
=== Putamen & Globus pallidus ===
-Axial view to start

-Identify LENS (explain lenticular nuclei)

-Use Sobel filter to help identify border between pallidum & putamen

-May need to segment as one in myelinating infant

- Switch to coronal view to retain shape

=== Putamen ===
- Vessel as inferior border  *       Watch out for claustrom as lateral border

=== Pallidum ===
- Sideways triangle

-Slightly higher intensity

== The Cerebral Hemispheres ==
The telencephalon composes the largest part of the brain. It is formed by two cerebral hemispheres, each one possessing a central cavity (the lateral ventricles) and being incompletely separated in the midline by a deep cleft, the transverse cerebral fissure, whose floor is formed by the the corpus callosum. The  corpus callosum is a large comissural fiber bundle connecting  the two cerebral hemispheres in the midline and is  the main connection between the hemispheres. Each hemisphere has tree poles – frontal, temporal and occipital – and tree surfaces – supero-lateral, medial and inferior.  Its surface shows depressions called sulci, which delimit the cerebral convolutions or gyri. Many sulci are inconsistent and do not receive specific denomination while others are relatively constant and are given specific names that help define areas and brain lobes. For the purpose of our segmentation we are going to study and carefully delineate the following sulci:

=== Lateral sulcus ===
also known under the eponym Sylvian sulcus – this is a deep fissure that begins in the base of the brain and separate the temporal lobe, located below it, from the frontal lobe, located above, then it runs towads the supero-lateral surface of the brain where it eventually divides into its ascendant, anterior and posterior rami. The posterior ramus is the longest one, running superiorly and posteriorly ending in the parietal lobe. That branch separates the parietal and frontal lobes from the temporal lobe.\

=== Central sulcus ===
it is a deep sulcus which runs obliquely in the supero-lateral surface of the cerebral hemisphere towards the posterior rami of the lateral sulcus and separates the frontal and parietal lobes.

=== Superior temporal sulcus ===
located in the supero-lateral surface of the temporal lobe, starting near the temporal pole, directed posteriorly, parallel to the lateral sulcus, separating the superior and middle temporal gyri.

{{attachment:sylvian+superior temporal.png|sylvian+superior temporal.png}}

Sylvian and Superior Temporal

=== Parieto-occipital sulcus ===
it is a deep groove in the posterior portion of the medial surface of the cerebral hemispheres, running inferiorly and slightly anteriorly in an acute angle with the calcarine sulcus to sepatate the parietal and occipital lobes.

=== Calcarine sulcus ===
it is located in the posterior part of the medial aspect of the cerebral hemispheres – starts at a level below the splenium of the corpus callosum and runs in a manner slightly curved towards the occipital pole

{{attachment:calcarine+parieto-occipital.png|calcarine+parieto-occipital.png}}

Calcarine and Parieto-Occiptal

=== Cingulate sulcus ===
better appreciated in the sagittal view, it has a course parallel to the  corpus callosum, saparated from this by the cingulate gyrus. Approximately at the level of the splenium of the corpus callosum, the Cingulate sulcus bifurcates becoming the  marginal rami superiorly and the subparietal sulcus postero-inferiorly.

{{attachment:calcarine+parieto-occipital+cingulum.png|calcarine+parieto-occipital+cingulum.png}}

Calcarine, Parieto-Occiptal and Cingulum

{{attachment:sylvian fissure.png}}

Sylvian Fissure in the coronal view

 . The brain and the spinal cord are enveloped by three membranes called meninges that gives support to the brain and are named, from exterior to interior, dura mater, arachnoid and pia mater. The dura mater is a thick membrane compose of two layers. The outer layers is thightly adherent to the inner surface of the cranial bones. The inner layer is surface is adeherent to the outer layer except in certain anatomical lines where it separates to enclose venous sinuses , which drain blood from the brain, and to form laminas that divides the cranial cavity in compartments. The most prominents laminas of dura mater, well observed on MR imaging, are the falx cerebri and the tentorium cerebelli. The first one run in the  transverse cerebral fissure between the cerebral hemispheres and the second separates the the occipital lobe and cererbellum, and is useful as a reference when delineating the surface of those structures.  The arachnoid is located between the dura mater and the pia mater. This is a delicate membrane attached to the inner surface of the dura mater and separate from the pia mater by CSF located in the sucarachnoid space with thin arachnoid fibres extending to the pial surface, however these fibers are not visible on conventional MR imaging. The inner most membrane is the pia mater, a thin membrane tightly adherent to the brain surface. Because this membrane is not visible on conventional MR imaging, during the segmentation the apparent interface between the CSF and neural tissue is used as the exterior boundary of the brain. The suggested approach to delineate the exterior boundary of the cerebral hemispheres is to use the intensity contour tool in the coronal view, trying to fit the outline tightly around the brain surface making sure not to exclude gray matter. After finding the best outline, manual editing is necessary to delineate the sulcal details with special emphasis to the sulci described above.

== The Cerebral Cortext/White Matter Interface ==
 . The cerebral cortex is a thin layer of gray matter on the surface of the cerebral hemisphere, following the folding of the brain’s surface, composed predominantly by neuronal bodies and dendrites, being responsible for intellectual faculties and higher mental functions. I corresponds to the region located between the CSF and the white matter. The white matter is composed of bundles of axons connecting the neurons in different areas of the brain as well as connecting the central nervous system and the peripheral system.
  . The myelin sheath is an electrical insulator and allows faster and more energetically efficient conduction of impulses. The myelination process corresponds to an increase in protein and lipid components of the

 . myelin sheath and alteration of the distribution of water molecules. This causes changes in MR signal intensity of the white matter with immature white matter showing low signal intensity and myelinated white matter showing high signal intensity. Although that process starts in fetal life and can go up to the third decade*, most of the myelination process occurs between term and the second year of life and because myelin affects the signal intensity of brain structures on MR imaging, neonatal brains will look different from adult brains and it is possible to notice progression of myelination across ages, specially in the first year of life.
  . During the first month of life, the cortex will appear with signal intensity higher than the unmyelinated white matter. As myelination progress white matter starts becoming more hyperintense when compared to the gray matter. During that progression the gray/white matter interface becomes indistinct with the current MR techniques. For that reason, segmentation of the gray and white matter will differ between children in the first and second year of life.  For the subjects in their first year of life, gray and white matter will be given the same label, meaning that it will not be necessary to delineate the gray white matter interface.  Despite of the fact that myelination is still in progress during the second year of life, specially in sub-cortical areas, in the sequence used for our the segmentation – T1-weighted images – most of the white matter will show signal intensity similar to the adult pattern. For that age group, the cortex and the white matter should receive specific labels. Intensity contour tool can be used to delineate the gray-white matter junction, with manual editing frequently needed, similar to the way that was described for the outline between CSF and cortex.

{{attachment:myelinationtable.png}}

== Data Analysis ==
=== Attaining a Voxel/Volume Count ===
This script will give you a measurement of the number of voxels and the volume (in mm3) of each structure. Each structure corresponds to a label number in the FreeView Lookup Table. For example, the Left-Cerebral-Exterior label corresponds to the number “1”. To run the script, open a terminal and change to the directory folder (cd) where your data lives.

*       To list the volume/voxel count of all structures in your segmentation as a text file, type:

 . compute_label_volumes.csh --vol “segmentation_volume_name”.mgz ∖ --out “preferred_path_to_and_name_of_text_file”.txt In the above, substitute the file names and remove “”. For example, if your original segmentation       volume is called “1_seg” and you wanted to save the output of the script to "ALLresults" in the         current directory, you would type: compute_label_volumes.csh --vol 1_seg.mgz --out ALLresults.txt

*       To list the volume/voxel count of one specific structure, type:

 . compute_label_volumes.csh --vol “segmentation_volume_name”.mgz ∖ --out "preferred_path_to_and_name_of_text_file”.txt ∖ --L “label number”
 In the above, substitute the file names and remove “”. For example, if your original segmentation       volume is called “1_seg”, you want to know the volume measurements of the Left-Cerebral-Exterior (1) label, and you wanted to write the output of the script to "LabelResult" in the current directory, you would type: compute_label_volumes.csh --vol n1_seg_danielle.mgz ∖ --out LabelResult.txt --L 1

*       If you want to save the result file to a specific location, such as your desktop, the above would change as:

 . compute_label_volumes.csh --vol n1_seg_danielle.mgz ∖ --out ~/Desktop/LabelResult.txt --L 1

=== Inter and Intra-rater Reliability Measurement ===
In order to compute intra-/inter-rater variability between segmentations of the same anatomy, you would run the following:

 . compute_interrater_variability “segmentation_volume_name”.mgz ∖
  . “segmentation_volume_name”.mgz ∖
 “preferred_path_to_and_outputprefix".txt

In the above, substitute the file names and remove “”. For example, if your two segmentation volumes are called “seg_file_1” and “seg_file_2”, and you wanted to write the output of the script to a file that has the prefix "output" in the current directory, you would type:

 . compute_interrater_variability seg_file_1.mgz seg_file_2.mgz output

The above script computes 5 measurements: 3 distance measures (mean Hausdorff, max Hausdorff, volume difference) and 2 overlap measures (Dice, Jaccard).

=== Creating/Viewing 3D Models ===
-Specify that the model is generated from a manual segmentation, not from the raw data *

-Explain the importance of the Threshold Values and how to choose an appropriate value for the structure you want to view *

-How to view all vs specific structures
