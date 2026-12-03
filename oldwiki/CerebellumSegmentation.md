#acl LcnGroup:admin,read,write,delete,revert
''This page is readable only by those in the LcnGroup''
<<BR>>
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT ==
For LCN faculty/staff: for the most up-to-date information please see here: https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/Cerebellum.aspx
----
<<BR>>
<<BR>>
= Cerebellum Segmentation =
This page details how to automate the cerebellum segmentation on a subject and how to manually edit it following a template. <<TableOfContents>>

== Generating Automated Labels ==
<<BR>> This part uses the SUIT atlas in spm8 and involves the following 3 steps.<<BR>>

To open spm, first open matlab by typing "matlab" into a terminal window. Make sure you are currently in your SUBJECTS_DIR.<<BR>>
Next, open spm by typing "spm" into the mabtlab window. <<BR>>
Select fMRI option in the spm8 window. <<BR>>
Under the toolbox options, select suit. <<BR>>
Now there should be a SUIT menu on the display window. The first 2 steps will be from this menu.

=== 1. Isolation ===

   Under the SUIT menu on the display window, select "Isolation". <<BR>> 
   In the Batch Editor window, for Subject Data <<BR>>
      Source Image = orig.nii <<BR>>
   Hit the green play button at the top to run the step. <<BR>>
   
   ''This step takes about 7-10 minutes.'' 

=== 2. Normalization ===

   After the Isolation step is finished, select the next step "Normalization" under the SUIT menu. <<BR>>
   Subject Data <<BR>>
      Source Image = c_orig.nii <<BR>>
      Cerebellar Mask = c_orig_pcereb_corr.nii <<BR>>
   Hit the green play button to start. <<BR>>
   
   ''This step takes about 5-10 minutes.'' 

=== 3. Normalise Write ===

   On the main spm8 menu, under the Normalise drop-down menu, select Normalise (Write). <<BR>>
   Subject Data <<BR>>
      Parameter File = orig_seg_inv_sn.mat<<BR>>
      Images to Write = Cerebellum-SUIT.nii (this file is taken from the altas). <<BR>>
   You'll also need to edit the following writing options: <<BR>>
   Bounding box <<BR>>
      -150 -150 -150 <<BR>>
      150 150 150 <<BR>>
   Voxel sizes<<BR>>
      1 1 1<<BR>>
   Interpolation<<BR>>
      Nearest neighbor<<BR>>
   After all the appropriate changes are made, hit the green play button. <<BR>>
  
   ''This step takes about 5 seconds.'' <<BR>><<BR>>

The output volume you want to look at for each subject is wCerebellum-SUIT.nii.
== Manually Editing the Labels ==


CerebellumWiki
