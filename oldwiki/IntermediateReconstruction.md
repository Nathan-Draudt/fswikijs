[wiki:Self:FreeSurferWorkFlows top] | [wiki:Self:BasicReconstruction previous] | [wiki:Self:HistoricalReconstruction next]

= FreeSurfer Intermediate Reconstruction Work Flow =

1. '''`source `''your_freesurfer_dir''`/SetUpFreeSurfer.csh`'''

2. '''`setenv SUBJECTS_DIR `''your_subjects_dir'''''

3. '''`mksubjdirs `''your_subject_name''`'''

4. '''`mri_convert `''your_dicom_file'' ''your_subject_name''`/mri/orig/001.mgz`'''

   If you have multiple scans from the same session, convert additional scans like:
   '''`mri_convert `''your_other_dicom_file'' ''your_subject_name''`/mri/orig/002.mgz`'''

5. '''`recon-all -autorecon1 -subjid `''your_subject_name'''''

6. Check the talairach transform:
   a. Make sure the talairach subject is linked to `$SUBJECTS_DIR`
      if not: '''`ln -s $FREESURFER_HOME/subjects/talairach $SUBJECTS_DIR/.`'''
   b. '''`tkregister2 --mgz --s `''your_subject_name''` --fstal`'''

   For intructions on how to fix bad talairachs tranforms, refer to:
    * FsTutorial/Talairach

7. Check the skull strip:
   '''`tkmedit `''your_subject_name''` brain.mgz -aux T1.mgz`'''

   For intructions on how to fix poor normalizations or skull strips, refer to:
    * FsTutorial/ControlPoints
    * FsTutorial/SkullStripTutorial

8. '''`recon-all -autorecon2 -subjid `''your_subject_name'''''

9. Check the white and pial surfaces:
   '''`tkmedit `''your_subject_name''` wm.mgz rh.white -aux brain.mgz`'''

   '''`tkmedit `''your_subject_name''` wm.mgz lh.white -aux brain.mgz`'''

   For intructions on editting the final surfaces, refer to:
    * FsTutorial/FixingDefects
    * FsTutorial/PialEdits
    * FsTutorial/FinalSurfEx

10. '''`recon-all -autorecon3 -subjid `''your_subject_name'''''

