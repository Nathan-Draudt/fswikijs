#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/OCT.aspx

----
<<BR>>
<<BR>>







'''Index''' <<TableOfContents>>

= OCT rigs =

== Thorlbas ==

|| SLD || LS2000B, Extended Bandwidth SLD Source, '''1325 nm''', BW > '''170 nm''' ||
|| Camera || '''1024 pixel''' InGaAs line scan camera operated at '''47,000 axial scans per second''' ||
|| Axial Resolution || '''4.7 um''' in air (3.5 um in tissue) ||
||<|2> Lateral resolution || Zeiss N-Achroplan 10x W, NA 0.3 : '''2.5 um''' ||
|| Olympus LUMPLANFL/IR 40× W, NA 0.8: '''1.25 um''' ||
||<|2> Depth of focus || Zeiss N-Achroplan 10x W, NA 0.3 : '''? um''' ||
|| Olympus LUMPLANFL/IR 40× W, NA 0.8: '''8 um''' ||

{{attachment:Resolution.jpg}}

== Octopus ==
|| SLD ||  ||
|| Camera ||  ||
|| Axial Resolution ||  ||
||<|2> Lateral resolution || Zeiss N-Achroplan 10x W, NA 0.3 :  ||
|| Olympus LUMPLANFL/IR 40× W, NA 0.8:  ||
||<|2> Depth of focus || Zeiss N-Achroplan 10x W, NA 0.3 :  ||
|| Olympus LUMPLANFL/IR 40× W, NA 0.8:  ||


= Human Studies =


== Temporal Isocortex ==

=== Sample demography  ===

|| Case ID || hemi || age || gender || date of death || clinical diagnosis ||neuropathology || PMI || COD || Notes ||
|| I21 Block 4 || lh ||  ||  || ||  || Control but some tangles; CAA ||  ||  || BB I ||
|| I25 Block 4 || lh || 63 || M || ||  || || <12hrs || lung cancer ||  ||
|| I27 Block 2 || lh ||86  || F || 4/4/2008 || history of dementia but not specific; pathology in olives in brainstem; early stage AD ||  || 12-24hrs || cardiac arrest || BB III ||
|| I32 iso 2 || kh || 45 || F || 9/13/2010 || control ||  || <24hrs ||  || ||

=== MRI scans  ===

The scans can be found in their respectcful folder in
'''/autofs/cluster/exvivo/rock/4/users/hires/'''

||  |||| MRI |||| DTI ||
|| Case ID || Hemi || TNC || Hemi || TNC ||
|| I21 Block 4 || I21_lh_recon || I21_temporalneocortex || I21_DT_47T || ||
|| I25 Block 4 || I25_lh_recon || I25_temporal_neocortex_block4 || I25_lh_bay6_diff || 25_temporalneocortex_DTI_47T_gradientfile_reoriented||
|| I27 Block 2 || I27_lh_lowres || I27_block2_temporalneocortex_sef_mef ||  || I27_temporalneocortex_DTI_47T_gradientfile ||
|| I32 iso 2 || I32_lh_lowres || I32_temporalneocortex_iso2 || I32_bay6_diffusion || I32_temporalneocortex_DTI_47t ||

=== Histology  ===

The photos of the histo slices can be found in their respectcful folder in
'''/autofs/cluster/exvivo/rock/4/users/hires/'''

|| Case ID || Nb of sections || Nissl # || Gallyas # || ThioflavinS # || path ||
|| I21 Block 4 || 40 || 5:5:40 || 4, 39 ||  || I21_temporalneocortex/histo ||
|| I25 Block 4 || 25 || 10:5:25 || 4, 24 || || I25_temporal_neocortex_block4/histo/temporal_neocortex_camera ||
|| I27 Block 2 || 40 || 10:10:40 || 4, 39 || 8, 13 || I27_block2_temporalneocortex_sef_mef/histo/temporal_neocortex_camera ||
|| I32 iso 2 || 40 || 5:5:40 || 4, 39 || 8, 13 || I32_temporalneocortex_iso2/histo/temporal_neocortex_camera/Gallyas ||


=== OCT ===

The final images can be found in their respective folders in
'''/autofs/cluster/exvivo/rock/4/users/hires/OCT_Studies/TemporalNeocortex/'''

The raw data can be found in
'''/autofs/cluster/oct/Project_TemporalNeoCortex/'''

=== Publication ===

''C. Magnain, J.C. Augustinack, M. Reuter, C. Wachinger, M.P. Frosch, T. Ragan, T. Akkin, V. Wedeen, D.A. Boas and B. Fischl.''
'''''Blockface histology with optical coherence tomography: A comparison  with Nissl staining.''''' ''NeuroImage'' '''84''' '':524--533, 2014.''

-------

== Hippocampus ==

=== Sample demography  ===

|| Case ID || hemi || age || gender || date of death || clinical diagnosis ||neuropathology || PMI || COD ||Notes ||
|| I12 || lh || 79 || M || || control ||  || 24hrs || pneumonia, cardiac disease, diabetes ||  ||
|| I25 || lh || 63 || M || ||  ||  || <12hrs || lung cancer ||  ||
|| I29 || rh || 68 || M || 5/20/2008 ||  || ||  <24hrs || Maligant mesothioloma and ischemic acute infarct (heart?) ||  ||
|| I32 || lh || 45 || F || 9/13/2010 || control ||  || <24hrs ||  ||  ||
|| I34 || rh || 73 || M || 2/14/2011 || control ||  || <24hrs ||  ||  ||
|| I35 || rh || 43 || F || 4/5/2011 || control ||  ||  || cardiac arrest ||  ||

=== MRI scans  ===

The scans can be found in their respectcful folder in
'''/autofs/cluster/exvivo/rock/4/users/hires/'''

||  |||||| MRI |||| DTI ||
|| Case ID || Hemi || EC || MTL || Hemi || MTL ||
|| I12 ||  || I12_150um_whole_hemi_5_24_2005 || I12_mtl_smallsol || || I12_DTI_47t ||
|| I25 ||  ||  ||  || ||  ||
|| I29 || I29_rh_recon || I29_RT_100um || I29_mtl_smallsol_rescan_111809 || I29_diffusion ||  ||
|| I32 || I32_lh_lowres || I32_lh_mtl_120um || I32_mtl_smallsol || I32_bay6_diffusion || I32_DTI_47T ||
|| I34 || I34_rh_lowres_brucescripts || I34_rh_mtl_120um || I34_mtl_smallsol || ||  ||
|| I35 || I35_rh_lowres_BSfieldmaps_rescan || I35_rh_mtl_120um ||  || I35_rh_bay6_diff ||  ||


=== Histology  ===

The photos of the histo slices can be found in their respectcful folder in
'''/autofs/cluster/exvivo/rock/4/users/hires/'''

|||| Case ID || Nb of sections || Nissl # || Gallyas # || ThioflavinS # || path ||
|| I12 || Block3 || 20 || 5:5:20 || 19 || 7, 12, 17 || histo/I12_MTL_block3 ||
|| I25 || Block4 || 5 || 5 (Need to be digitized) ||  || 1 ||  ||
|| I29 || Block1 || 25 || 5:5:25 || 4, 24 || || histo/I29_MTL_block1 ||
||<|3> I32 || Block3 || 20 || 5:5:20 || 19 ||  || histo/I32_MTL_block3 ||
|| Block4 || 25 || 5:5:25 || 4, 24 || 12 || histo/I32_MTL_block4 ||
|| Block5 || 26 || 1:5:26 || 25 ||  || histo/I32_MTL_block5 ||
||<|3> I34 || Block2 || 25 || 5:5:25 || 24 ||  || histo/I34_MTL_block2 ||
|| Block3 || 10 || 5, 10 || 9 ||  || histo/I34_MTL_block3 ||
|| Block4 || 15 || 5:5:15 || 14 || 12 || histo/I34_MTL_block4 ||
|| I35 || Block5 || 55 || 5:5:55 (Need to be digitized) ||  || 1, 26, 51 ||  ||


=== OCT ===

The final images can be found in their respective folders in
'''/autofs/cluster/exvivo/rock/4/users/hires/OCT_Studies/Hippocampus/'''

The raw data can be found in
'''/autofs/cluster/oct/Project_Hippocampus/'''

__High resolution images__ of the hippocampus and dentate gyrus were acquired for:
 * I32 Block4
 * I34 Block3
 * I32 Block4

-------

== Neuron Localization ==

=== Sample demography  ===

|| Case ID || hemi || age || gender || date of death || clinical diagnosis ||neuropathology || PMI || COD || Notes ||
|| I25 || lh || 63 || M || ||  || || <12hrs || lung cancer ||  ||
|| I32 || lh || 45 || F || 9/13/2010 || control ||  || <24hrs ||  ||  ||
|| I34 || rh || 73 || M || 2/14/2011 || control ||  || <24hrs ||  ||  ||
|| I35 || rh || 43 || F || 4/5/2011 || control ||  ||  || cardiac arrest ||  ||

=== OCT  ===
The final images can be found in their respective folders in
'''/autofs/cluster/exvivo/rock/4/users/hires/OCT_Studies/TemporalNeocortex/''' with the corresponding Nissl stained slices. The registration and segmentations are also located there.

The raw OCT data can be found in
'''/autofs/cluster/oct/Project_Neurons/'''

 * '''''__Entothinal cortex__'''''
|| Case ID || Sample || Slice # ||  Notes ||
||<|2> I25 Block2 ||<|2> EC2 ||<#80FF80> 1 || ||
||<#80FF80> 3 || ||
||<|2> I32 Block3 || EC3 ||<#80FF80> 1 || ||
|| EC4 ||<#80FF80> 1 || ||
||<|2> I34 Block3 ||<|2> EC2 || 1 ||<|2> AD case --> pb for registration ||
|| 3 ||
||<|4> I34 Block2 ||<|2> EC2 ||<#FF8080> 1 ||<|2> AD case; bad embedding ||
||<#FF8080> 3 ||
||<|2> EC3 ||<#FF8080> 1 ||<|2> AD case; torn slices ||
||<#FF8080> 3 ||
||<|5> I35 Block5 ||<|3> EC2 ||<#FF8080> 1 || No air the the OCT table ||
||<#FF8080> 3 || OCT: intensity saturation ||
||<#80FF80> 5 || Slice thicker than 50um ||
||<|2> EC3 ||<#80FF80> 1 || Slice cut in a wedge ||
|| 3 || Slice cut in a wedge ||

  green: used for the article.
  red: not usable


 * '''''__Other areas__'''''
|| Case ID || Sample || Slice # ||  Notes ||
|| I32 || MTR2 || || 10x only: no visible neurons, lots of fibers ||
|| I32 || MTR4 || || ||
|| I35 || V1 || || 40x: no visible neurons ||


=== Publication ===

''C. Magnain, J.C. Augustinack, E. Konukoglu, M.P. Frosch, S. Skadzic, A. Varjabedian, N. Garcia, V. Wedeen, D.A. Boas and B. Fischl.''
'''''Optical Coherence Tomography Visualizes Neurons In Human Entorhinal Cortex.''''' ''Neurophotonics'', ''Accepted''.

-------

== Brain Survey  ==

=== Sample demography  ===

|| Case ID || hemi || age || gender || date of death || clinical diagnosis ||neuropathology || PMI || COD || Notes ||
|| I32 || lh || 45 || F || 9/13/2010 || control ||  || <24hrs ||  ||  ||

=== Tissue Samples  ===

|| |||| I32 |||| ? ||
|| Region || 10x || 40x || 10x || 40x ||
|| Hippocampus || Block 3, 4, 5 ||  Block 4: HP and DG || || ||
|| Temporal Isocortex || Done || BA 20 || || ||
|| Amygdala || Done ||  || || ||
|| Medulla || Done || Done ||  ||  ||
|| Mid-Brain || Done || Done || ||  ||
|| Cerebellum || Done || Done || ||  ||
|| Cingultate || Done ||  || ||  ||
|| Motor Cortex || ?  || ? || ||  ||
|| Orbitofrontal || Done ||  ||  || ||
|| Thalamus || Done || Done || ||  ||
|| Visual Cortex || Done ||  ||  || ||
|| Somatosensory Cortex ||<#FF8080> ||<#FF8080> || || ||
|| Auditory Cortex ||<#FF8080> ||<#FF8080> || || ||





== Alzheimer's disease: NFT, Amyloid plaques  ==

=== Sample demography  ===

|| Case ID || hemi || age || gender || date of death || clinical diagnosis ||neuropathology || PMI || COD ||Notes ||
|| I12 || lh || 79 || M || || control ||  || 24hrs || pneumonia, cardiac disease, diabetes ||  ||
|| A66 ||  || 87 || M ||  || control ||  || 48hrs ||  ||  ||
|| A77 ||  || 87 || M ||  || AD || BB III ||  ||  || fixative PFA ||


=== OCT  ===
The final images can be found in their respective folders in
'''/autofs/cluster/exvivo/rock/4/users/hires/OCT_Studies/AD/''' with the corresponding Thioflavin stained slices. The registrationis also located there.

The raw OCT data can be found in
'''/autofs/cluster/oct/Project_AD/'''

|| Case ID || Sample || Slice # ||  Neuropatholgy || Notes ||
|| I12 || EC3 || 1 || Amyloid plaques || ||
||<|2> A66 ||<|2> PC3 || 3 || ||  ||
|| 5 ||  || ||
|| A72 || EC3 || 1 ||  ||  ||


-------

== BrainStem ==

-------

== Traumatic Brain Injury (TBI) ==

Project with Brian Edlow.

=== Sample demography  ===

EXC002 (formely named EC002 and ARAS_1_TBI): 4 slices in cryo in freezer
-------

== Cerebral Amyloid Angiopathy (CAA) ==

Project with Yael Reijmer.
-------

== Brain tumor ==

Project with Jayashree Kalpathy-Cramer, Yi-Fen Yen, Abbas Yassen.


|| Case ID || MRI || Dyes ||  OCT || TPM || Histology ||
|| U87_01|| || T1w_pre, T1w_post, T2w, DCE_pre, DCE_Gd|| None || slice 7 (no tumor) and 26 (tumor, 10x and 40x)  ||  ||
|| U87_02|| |||||||| No Tumor ||
|| U87_06|| || T1w_pre, T1w_post, T2w|| Lectin + Rhodamine beads || slice 1 (no tumor) and 25 (tumor, 10x and 40x)  || Slice 25 (4x and 20x) ||
|| U87_07|| || T2w ||  || Volume (81 slices)  || slices 30,31, 32, 34, 35, 37, 39, 40, 41  ||
|| U87_08|| || T1w_post, T2w||  || slices 1-6 ||  ||
|| MGG4_01|| || T2w (alive: motion, dead) || None, immersion fixation ||  ||  ||

----------

= Animal Studies =

== White matter differences in young / old mice ==

We worked with Nobu Miyamoto and Ken Arai to image the corpus callosum (white matter tract) 14 days after a white matter injury. We used a 2-month-old and a 8-month-old mice to compare the integrity of the cc.

The full coronal section of the brain were imaged, as well as volumetric data of the corpus callosum. All the data can be found in '''/autofs/space/sangwoo_002/users/cmagnain/Project_Mouse_WM/'''

''N. Miyamoto, L.D.D. Pham, K. Hayakawa, T. Matsuzaki, J.H. Seo, C. Magnain, C. Ayata, K.W. Kim, D. Boas, E.H. Lo and K. Arai. (2013).'' '''''Age-related decline in oligodendrogenesis retards white matter repair in mice.''''' ''Stroke,'' '''''44''''' ''(9), 2573-2578.''

-------

== Mouse heart ==

Project with Will Kostis.

All the data can be found in '''/autofs/cluster/oct/Project_MouseHeart/'''
----------

= Softwares =


== Mosaicing ==

-------

== Non Linear Registration ==

All the softwares needed to register 2 images (<source image> and <target image>) have been implemented by Ender Konukoglu. You can request them from them if you don't have access to the folders.
 Email: enderk@nmr.mgh.harvard.edu

The softwares can be found here: '''/autofs/space/oswin_001/users/cmagnain/InteractiveRegistration/'''

Both images must have the same pixel size and this information have to be coded in the header.
 1. __Pixel size:__ Set the pixel size (''<pix_x>'', ''<pix_y>'') of ''<image_orig>'' with '''ImageSetPixelSize'''
{{{
./ImageSetPixelSize <image_orig> <image_with_pixel_size> <pix_x> <pix_y>
}}}


 1.#2 __Downsampling:__ If the images <source image> and <target image> don't have the same pixel size, one of the image must be downsample by a  ''<factor>'', calculated as follow: ''pix_target / pix_orig''. Avoid to upsample the image. You can use '''ImageDownSampler2D'''
{{{
./ImageDownSampler2D <image_orig> <image_downsampled>  <factor_x>  <factor_y>
}}}

 1.#3 __Registration:__ Here is the protocol to register <source image> to <target image>. This can be found in the same folder ('''Manual_InteractiveRegistration.txt''')
{{{
Usage:
	./InteractiveRegistration2D
	./InteractiveRegistration2D <source image> <target image>
	./InteractiveRegistration2D <source image> <target image> <point list>


<source image>  and <target image> must have the same pixel size.

File --> Open Source --> <Nissl data>
File --> Open Target --> <OCT data>


To register the <source image> to the <target image>:
Edit --> Edit Overlay

To create new <point list>:
	- on <source image>: Ctrl + left click (blue points)
	- on <target image>: Shift + left click (green points)
	The corresponding points must be selected in the same order.
To open a text file containing a <point list>, click on "Load Points".
To save the <point list>, click on "Save Points"

To erase the latest points: Ctrl + z
To erase all points, click on "Clear Points"

To register the image, click on "Live Deform"
You can keep on adding points, and vizualize the regitration by clicking on "Live Deform".
Use "Show Grid" to visualize the deformation on the <source image> (i.e. quality control)

Once you are satisfied, save the <point list> and click on "Deform and Save" to save the <source image> deformed to the <target image>


Shortcuts:
To zoom: Ctrl + mouse wheel
To toggle between images: Alt + c


}}}

 1.#4 __Registration accuracy:__ Using the ''<point list>'' created during the registration, we can analyze the registration accuracy using '''OCT_Registration_Accuracy.py'''. The program will choose N corresponding points (from 5 to 300, by increment of 5, however those parameters can be modified). For each N numbers, it will performed 100 experiments where N points are chosen randomly, the remaining points are registered and the average registration error (mean and std over the 100 experiments) is recorded in ''<output matrix file>''. ''<output image file>'' save the graph of the registration accuracy.
{{{
./OCT_Registration_Accuracy.py -p <point list> -i <output image file> -m <output matrix file>
}}}


 1.#5 __Random registration:__ You can generate the scattered plot of a random registration with '''OCT_RandomRegistration.py'''. ''<point list>'' is the point list generated by the registration, ''<number of points>'' is the number of point used to compute the transformation, ''<output matrix file>'' records the registered points and ''<output image file>'' is the scattered plot: red for the points selected for computing the transformation, blue for the ''<source image>'' points and green for the ''<target image>'' points.
{{{
./OCT_RandomRegistration.py -p <point list> -i <output image file> -m <output matrix file> -n <number of points>
}}}


 1.#6 __Affine Components:__ We can also evaluate the mean affine transform components using ''<point list>'' with '''ComputeAffineComponents.py'''. It will return a file ''<output file name>'' containing the '''''rotation angle''''' (in degrees), the '''''shear''''', the '''''translation''''' in X and Y, as well as the '''''scaling''''' in X and Y.
{{{
./ComputeAffineComponents.py -p <point list> -o <output file name>
}}}


-------

== Robust Affine Registration ==

We use affine registration for larger samples. It was used for the '''temporal isocortex''' project to register OCT images to blockface and histological images.

 1. Source the FS environement
{{{
nmrdev
}}}

 1.#2 Make sure the images are grayscale.
{{{
convert -type Grayscale <OCT image_orig> <OCT image_orig>
convert -type Grayscale <Histo image_orig> <Histo image_orig>
convert -type Grayscale <Blockface image_orig> <Blockface image_orig>
}}}

 1.#3 Convert the images to .mgz files
{{{
set scale = 4.2 #This can be changed so the samples have the same size approximately
mri_convert -iis $scale -ijs $scale -iks 1 <Histo image_orig> <Histo mgz_orig>
mri_convert -rl <Histo mgz_orig> <OCT image_orig> <OCT mgz_orig>
mri_convert -rl <Histo mgz_orig> <Blockface image_orig> <Blockface mgz_orig>

mri_convert -iks $scale <Histo mgz_orig> <Histo mgz_orig>
mri_convert -iks $scale <OCT mgz_orig> <OCT mgz_orig>
mri_convert -iks $scale <Blockface mgz_orig> <Blockface mgz_orig>
}}}

 1.#3 Register the images. You can use different cost (NMI or robust entropy).
{{{
mri_robust_register \
 --mov <mgz source> --dst <mgz target> --cost NMI --mapmov <mgz source_registered> \
 --lta <lta file> --affine

mri_robust_register \
 --mov <mgz source> --dst <mgz target> --cost ROBENT --radius 7 --satit \
 --entmov entmov.mgz --entdst entdst.mgz --weights weights.mgz --iscale \
 --mapmov <mgz source_registered> \
 --lta <lta file> --affine --minsize 130

mri_robust_register \ # BEST RESULT SO FAR
 --mov <mgz source> --dst <mgz target> --cost ROBENT --radius 7 --sat 8 \
 --entmov entmov.mgz --entdst entdst.mgz --weights weights.mgz --iscale \
 --mapmov <mgz source_registered> \
 --lta <lta file> --affine --minsize 130
}}}


''C. Wachinger, P. Golland, C. Magnain, B. Fischl, & M. Reuter. (2014).'' '''''Multi‐modal robust inverse‐consistent linear registration.''''' ''Human brain mapping.''
-------

== Segmentation ==

The programs to segment the neurons in the OCT and Nissl images can be found in '''/autofs/space/monster_003/users/cmagnain/Programs/PYthonCode/'''. They are based on adaptative thresholding. You need to set the pixel size (''<pixelX>'' and ''<pixelY>'') according to the images. You also define the minimum and maximum area size to exclude features that are not neurons (''<minSize>'' and ''<maxSize>'').
{{{
set pixelX = 0.39
set pixelY = 0.39
set minSize = 100
set maxSize = 10000
python Segment_Cells_OCT_AdaptiveThreshold.py <OCT image> <OCT Segmentation image> $pixelX $pixelY $minSize $maxSize

set pixelX = 0.39
set pixelY = 0.39
set minSize = 100
set maxSize = 10000
python Segment_Cells_NISSL_AdaptiveThreshold.py <Nissl image> <Nissl Segmentation image> $pixelX $pixelY $minSize $maxSize
}}}

== Convert .mat to .nii ==

Here is a Matlabd function to convert a 3D volume from Matlab to a nifti file (.nii). You would need to source the FS environment before open Matlab.

{{{
function MakeNii(name, I, resolution)
    colres = resolution(1);
    rowres = resolution(2);
    sliceres = resolution(3);

    mri.vol = I;
    mri.volres=resolution;
    mri.xsize=colres;
    mri.ysize=rowres;
    mri.zsize=sliceres;
    mri.vox2ras0 = diag([colres rowres sliceres 1]);% resolution in mm, note order of col and row
    MRIwrite(mri,name) 
end
}}}

Here is an example of use considering the volume I(X,Y,Z).
{{{
resolution = [Res_X Res_Y Res_Z]; %in mm
MakeNii( 'Test.nii' , I , resolution );
}}}


-------

= Links =
FreeSurfer, ExVivo

= Author/s =
CarolineMagnain
