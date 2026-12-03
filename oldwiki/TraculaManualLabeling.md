#acl TraculaGroup:read,write,delete,revert All:

=== Locations ===

* trk and fa files: /space/pluto/1/users/MIND

* The files you will work with are in the 'dtk' dir within each subjects' dir: 

* M*/dtk/dti45.trk  --> the file with all the tracts that you will start with

* M*/dtk/dti45_fa.nii --> the fa file you will have to load to see anatomical information

* M*/dtk/aparc+aseg_reg.nii.gz --> the segmentation file you will have to load to get the brainstem and precentral ROIs

* The labeled tracts and scenes of the 60 MGH subjects are here: /autofs/space/pluto_001/users/ppanneck/mind/M*

=== How to start ===

* Here are the steps you would do: 
  
  cd M*/dtk
  ~rpwang/bin/trackvis_64 dti45.trk

  File >  Load Image (or use the Head with the + icon)

  Load the fa: dti45_fa.nii


  

  You can also open TrackVis with

  ~rpwang/bin/trackvis_64

  File > Open Track 

  Load the dti 45.trk

  File >  Load Image (or use the Head with the + icon)

  Load the fa: dti45_fa.nii







=== General advice ===

* Hide Track 1 before you make any ROIs.

* Be sure that none of the other Tracks you create have on a slice filter or Skip (uncheck the boxes)

* Under Color Code Scheme choose 'Every Segment' to see true directional colors.

* Save your scene often.

* Be consistent naming the tracts and ROIs.

* The brainstem and precentral ROIs do not need to be saved - they will save automatically in your scene. Disks and balls also do not need to be saved.

* You can load two images, e.g. the standard dti45_fa.nii file and the colored dti45_asegmask_fa_color.nii version and switch between them by selecting them in the little box right to Map under Image (next to the sagital, coronal and axial views).

* For cutting: the ROI has to be a disk. When applied under Cutters filter of the respective tract it cuts off the part behind the disk in the direction that the arrow points to (so in this case the orientation of the disk is important).

* Merging ROIs: 


source freesurfer: source /usr/local/freesurfer/nmr-dev-env


fslmaths input_volume -add input_volume2 output_volume, e.g.: fslmaths lh.cab_splenium_roi.nii -add lh.cab_pons_roi.nii lh.cab_splenium_pons_roi.nii

=== The meaning of the tract colors ===

* blue means the tract is superior to inferior (or vice versa)

* red means the tract is left to right (or vice versa)

* green means the tract runs anterior to posterior (or vice versa)

=== Labeling instructions ===

* Except for the CST, most of the ROIs must be drawn by hand. > ROI > Hand draw

* Click the pencil sign to draw and the eraser sign to erase. 

* For freehand click the ~ icon. You can outline the wm you want in your ROI and then use the Fill icon to quickly label all the voxels inside your outline.

* The square and the circle icons can be used to fastly color bigger areas with an angular or round outline. 


''' CCG: ''' Select coronal slices in the middle of splenium and genu and label the ROIs. If the streamlines appear but are not long enough to connect both ROIs, you can merge the two original ROIs: 

Source freesurfer: source /usr/local/freesurfer/nmr-dev-env 

fslmaths input_volume -add input_volume2 output_volume: e.g.: fslmaths lh.ccg_splenium_roi.nii -add lh.ccg_genu_roi.nii lh.ccg_genu_splenium_roi.nii

and draw an additional ROI on a coronal slice in the middle between splenium and genu.


''' CAB: ''' Select coronal slices in the middle of splenium and anterior to the pons and label according to the Wakana paper. If the streamlines appear but are not long enough to connect both ROIs, you can merge the two original ROIs:

Source freesurfer: source /usr/local/freesurfer/nmr-dev-env

fslmaths input_volume -add input_volume2 output_volume: e.g.: fslmaths lh.cab_splenium_roi.nii -add lh.cab_pons_roi.nii lh.cab_splenium_pons_roi.nii

and draw an additional ROI on a coronal slice in the middle between splenium and genu.

{{attachment:screenshot_lh_ccg_cab.png}}


''' CST: ''' ROI >  From Analyze Image (or use the rectangle with the * icon) 

Load the segmentation: aparc+aseg_reg.nii.gz
Duplicate it twice by right clicking on it and choosing "duplicate". You can rename it in the property tab to keep track of which is what. For each ROI, you've made use the threshold under the ROI tab to create the brainstem, rh.precentral, and lh precentral.

threshold 16 to 16 for brainstem

threshold 1024 to 1024 for lh.precentral

threshold 2024 to 2024 for rh.precentral

threshold 10 to 10 for lh.thalamus

threshold 49 to 49 for rh.thalamus


Put brainstem and lh precentral in one Track.You can do this by right clicking on brainstem and choosing 'Create New Track Group'. Then from that Track Group, right click and choose 'Toggle Existing ROI' and choose lh precentral to add it to that track. Use the same method to toggle lh.thalamus to the track. In order to eliminate the streamlines that go through thalamus go to lh.thalamus under ROI Filters. By default the setting is Any Part. Click at the box at the right and change to no part to get rid of the streamlines that pass thalamus.   

Do the same for brainstem and rh precentral in another Track. 

Hide the ROIs to check if any other fibers need to be eliminated.

Remove fibers that go to cerebellum and/or lateral and/or towards frontal. You can use disks for this by changing them to "No Part" under 'ROI Filters' in the Track Tab.

We will err on the side of losing CST vs. having extra tracts in there that are not CST.


Check sagittal view to make sure all fibers in brainstem. if goes into cerebellum, eliminate with a disk.


It's okay if superior fibers are quite posterior. In Jean's anatomy pictures, there was one case where it even went past the splenium. But beware of going into sensory cortex. They should not go way post the precentral ROI or past the occiptal lobe.


Crossing fibers in brainstem in coronal view that are in the superior section of the brainstem are corticopontine and should be removed.

Aqua colored fibers are suspicious.

{{attachment:screenshot_lh_cst.png}}

''' ATR: ''' Draw the ROIs on the coronal slices according to the Wakana Paper. Sometimes you dont see the thalamus in the coronal slice at the anterior edge of pons. In this case you scroll posterior until the thalamus appears. I often got better results labeling the thalamus in a rather anterior slice, instead of choosing the slice in which the thalamus has the biggest diameter. 

{{attachment:screenshot_lh_atr.png}}

''' SLF: ''' Draw the ROIs according to the Wakana Paper. Sometimes it helps to extend the second ROI (the one in the middle of Splenium) in superior direction.

{{attachment:screenshot_lh_slf.png}}

''' SLFt: ''' Following the instructions of the Wakana Paper in some subjects I didnt manage to show the temporal part of the SLF. Please let me know if you have any advice.

{{attachment:screenshot_lh_slft.png}}

''' SLFp: ''' The parietal part of the SLF. You can use the ROIs that you where drawing before for the SLF and SLFt: use ?h.slf_fornix_roi and create a new tract. Toggle existing ROIs: ?h.slf_splenium ROI and ?h.slft_roi. Under Filters set "no part" for the ?h.slft_roi. 

''' ILF: ''' -> Wakana

{{attachment:screenshot_lh_ilf.png}}


''' Uncinate: ''' The first ROI of the Uncinate is the same as the second ROI of the ILF, so you don't need to draw it again. Right click on it and create new track group. This way you see all the streamlines passing that ROI. I find it helpful to see the tract that goes to the frontal lobe, when drawing the second ROI. That way you can make sure not to miss a part of the tract.

{{attachment:screenshot_lh_unc.png}}

''' Fmajor: ''' -> Wakana

{{attachment:screenshot_lh_fmajor.png}}

''' Fminor: ''' -> Wakana

{{attachment:screenshot_lh_fminor_roi.png}}
 

=== Naming tracts and ROIs ===

For the 11 tracts (according to the Wakana paper):

'''* Tract #1:''' Cingulum cingulate gyrus part: ''?h.ccg.trk''


ROIs: ''?h.ccg_splenium_roi.nii'' ; ''?h.ccg_genu_roi.nii''

''?h.ccg_new.trk:'' For some subject it is necessary to draw an additional ROI in the middle between those two in order to get the tract. This additional ROI is then named ''?h.ccg_middle_roi.nii'' and  the two ROIs mentioned above are merged to ''?h.ccg_genu_splenium_roi.nii.gz''. This tract is called ''?h.ccg_new.trk''.

'''* Tract #2:''' Cingulum hippocampal part/ Cingulum angular bundle: ''?h.cab.trk''

ROIs: ''?h.cab_splenium_roi.nii'' ; ''?h.cab_pons_roi.nii''


''?h.cab_new.trk:'' For some subject it is necessary to draw an additional ROI in the middle between those two in order to get the tract. This additional ROI is then named ''?h.cab_middle_roi.nii'' and  the two ROIs mentioned above are merged to ''?h.cab_splenium_pons_roi.nii.gz''. This tract is called ''?h.cab_new.trk''.

'''* Tract #3:''' Cortico-spinal tract: ''?h.cst.trk''

ROIs: the ROIs for brainstem and precentral region are loaded from freesurfer aparc+aseg and do not need to be saved 

'''* Tract #4:''' Anterior thalamic radiation: ''?h.atr.trk''

ROIs: ''?h.atr_caps_int_roi.nii'' ; ''?h.atr_thalamus_roi.nii''

'''* Tract #5:''' Superior longitudinal fasciculus: ''?h.slf.trk''

ROIs: ''?h.slf_fornix_roi.nii'' ; ''?h.slf_splenium_roi.nii''

'''* Tract #6:''' The temporal component of the SLF: ''?h.slft.trk''

ROIs: ''?h.slf_fornix_roi.nii'' (because it is the same as in the slf) ; ''?h.slft_roi.nii''

''' Tract # 6a: ''' The paritetal part of the slf: ''?h.slfp.trk''

ROIs: ''?h.slf_fornix_roi.nii'' ; ''?h.slf_splenium_roi.nii'' ; ''?h.slft_roi.nii''

''' * Tract #7:''' Inferior longitudinal fasciculus: ''?h.ilf.trk''

ROIs: ''?h.ilf_cingulum_roi.nii'' ; ''?h.ilf_temp_roi.nii''

Allisons version: ''?h.ilf.trk'': ''?h.ilf_end_roi.nii'' ; ''?h.temp_lobe_roi.nii''

''' * Tract #8:''' Inferior fronto-occipital fasciculus: we don't do this one. 

''' * Tract #9:''' Uncinate fasciculus: ''?h.unc.trk''

ROIs: ''?h.ilf_temp_roi.nii'' (because it is the same as in the ilf) ; ''?h.unc_front_roi.nii''

Allisons version: ''?h.uncinate.trk'': ''?h.temp_lobe_roi.nii'' ; ''?h.uncinate_end_roi.nii''

''' * Tract #10:''' The forceps major: ''fmajor.trk''

ROIs: ''lh.fmajor_roi.nii'' ; ''rh.fmajor_roi.nii''  

''' * Tract #11: ''' The frontal projection of the corpus callosum (the forceps minor): ''fminor.trk''

ROIs: ''lh.fminor_roi.nii'' ; ''rh.fminor_roi.nii''  

|| Note: the '?' should be replaced by 'l' or 'r' for right and left hemisphere ||

 
