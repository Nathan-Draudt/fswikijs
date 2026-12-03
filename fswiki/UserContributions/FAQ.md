---
title: FAQ
description: 
published: true
date: 2026-03-30T20:58:13.875Z
tags: 
editor: markdown
dateCreated: 2026-03-30T20:58:11.057Z
---

# FAQ
    

---

The purpose of this FAQ is to provide a Wiki space where users can add the most frequent questions to avoid asking already answered questions in the support list.

Contents

1.  [General](#General)
    1.  [Q. How can I help this FAQ?](#Q._How_can_I_help_this_FAQ.3F)
    2.  [Q. What are the advantages of FreeSurfer over VBM?](#Q._What_are_the_advantages_of_FreeSurfer_over_VBM.3F)
    3.  [Q. How do I know the version of FreeSurfer I'm running?](#Q._How_do_I_know_the_version_of_FreeSurfer_I.27m_running.3F)
    4.  [Q. Is the FreeSurfer source code available?](#Q._Is_the_FreeSurfer_source_code_available.3F)
2.  [Computing](#Computing)
    1.  [Q. How long does it take to finish a reconstruction?](#Q._How_long_does_it_take_to_finish_a_reconstruction.3F)
    2.  [Q. How can I reduce the time of recon-all in a group of patients?](#Q._How_can_I_reduce_the_time_of_recon-all_in_a_group_of_patients.3F)
    3.  [Q. I want to use freesurfer to quantify cortical thickness, and I want to use the software under Linux. What equipment for computer do you recommend?](#Q._I_want_to_use_freesurfer_to_quantify_cortical_thickness.2C_and_I_want_to_use_the_software_under_Linux._What_equipment_for_computer_do_you_recommend.3F)
    4.  [Q. Is it possible to run FreeSurfer in Ubuntu Linux?](#Q._Is_it_possible_to_run_FreeSurfer_in_Ubuntu_Linux.3F)
    5.  [Q. Could I run multiple instances of Freesurfer (on my virtual box)?](#Q._Could_I_run_multiple_instances_of_Freesurfer_.28on_my_virtual_box.29.3F)
3.  [Acquisition](#Acquisition)
    1.  [Q. Is it recommended that people use memprage? How are they analyzed? Just sqrt sum sqr of the echoes? Or is there something more elaborate?](#Q._Is_it_recommended_that_people_use_memprage.3F_How_are_they_analyzed.3F_Just_sqrt_sum_sqr_of_the_echoes.3F_Or_is_there_something_more_elaborate.3F)
    2.  [Q. Are there suggested scan sequences which you recommend I use with Freesurfer?](#Q._Are_there_suggested_scan_sequences_which_you_recommend_I_use_with_Freesurfer.3F)
    3.  [Q. Is it possible to analyze clincial structural MRI exams with help of Freesurfer?](#Q._Is_it_possible_to_analyze_clincial_structural_MRI_exams_with_help_of_Freesurfer.3F)
4.  [Processing/Re-processing Data in FreeSurfer](#Processing.2FRe-processing_Data_in_FreeSurfer)
    1.  [Q. Can I run some cases in my dataset using one version of FreeSurfer and others using a different version of FreeSurfer?](#Q._Can_I_run_some_cases_in_my_dataset_using_one_version_of_FreeSurfer_and_others_using_a_different_version_of_FreeSurfer.3F)
    2.  [Q. How to run recon-all in a ssh terminal](#Q._How_to_run_recon-all_in_a_ssh_terminal)
    3.  [Q. I had a \[Power Outage|Computer Failure|Spilled coffee on computer|etc\], how can I resume the recon-all?](#Q._I_had_a_.5BPower_Outage.7CComputer_Failure.7CSpilled_coffee_on_computer.7Cetc.5D.2C_how_can_I_resume_the_recon-all.3F)
    4.  [Q. I have a subject which has been running for a really long time in recon-all, how can I tell if there is something wrong?](#Q._I_have_a_subject_which_has_been_running_for_a_really_long_time_in_recon-all.2C_how_can_I_tell_if_there_is_something_wrong.3F)
    5.  [Q. I have already skull-stripped data. Can I submit it to recon-all?](#Q._I_have_already_skull-stripped_data._Can_I_submit_it_to_recon-all.3F)
    6.  [Q. I made white matter and pial edits to my volume. Do I need to run -autorecon2-wm and when that is finished run -autorecon2-pial?](#Q._I_made_white_matter_and_pial_edits_to_my_volume._Do_I_need_to_run_-autorecon2-wm_and_when_that_is_finished_run_-autorecon2-pial.3F)
    7.  [Q. One of my cases doesn't have the cerebellum so I adjusted the watershed threshold to fix it. However, at one threshold, the cerebellum is still not included, and at the next the entire skull is there. What should I do?](#Q._One_of_my_cases_doesn.27t_have_the_cerebellum_so_I_adjusted_the_watershed_threshold_to_fix_it._However.2C_at_one_threshold.2C_the_cerebellum_is_still_not_included.2C_and_at_the_next_the_entire_skull_is_there._What_should_I_do.3F)
    8.  [Q. One or more of the files in a subject's directory was accidentally deleted or has become corrupted. How do I recreate the missing file(s)?](#Q._One_or_more_of_the_files_in_a_subject.27s_directory_was_accidentally_deleted_or_has_become_corrupted.__How_do_I_recreate_the_missing_file.28s.29.3F)
5.  [Common Error messages](#Common_Error_messages)
    1.  [Q. Help! I got this error message: "mri\_watershed error: GLOBAL region of the brain empty!" - what should I do?](#Q._Help.21_I_got_this_error_message:_.22mri_watershed_error:__GLOBAL_region_of_the_brain_empty.21.22_-_what_should_I_do.3F)
    2.  [Q. I get an error message from the Talairach Failure Detection. What does this mean?](#Q._I_get_an_error_message_from_the_Talairach_Failure_Detection._What_does_this_mean.3F)
    3.  [Q. I get an error during the mri\_ca\_label step while running recon-all. The last thing it says is: "saving intensity scales to aseg.auto\_noCCseg.label\_intensities.txt". What's wrong?](#Q._I_get_an_error_during_the_mri_ca_label_step_while_running_recon-all._The_last_thing_it_says_is:_.22saving_intensity_scales_to_aseg.auto_noCCseg.label_intensities.txt.22._What.27s_wrong.3F)
    4.  [Q. I get an error during the Talairach transform step when running recon-all on ANALYZE images. Why is this happening?](#Q._I_get_an_error_during_the_Talairach_transform_step_when_running_recon-all_on_ANALYZE_images.__Why_is_this_happening.3F)
6.  [FreeSurfer Output Questions](#FreeSurfer_Output_Questions)
    1.  [Q. The surfaces near the medial wall, hippocampus, and amygdala aren't accurately following the structures there. How can I fix this?](#Q._The_surfaces_near_the_medial_wall.2C_hippocampus.2C_and_amygdala_aren.27t_accurately_following_the_structures_there._How_can_I_fix_this.3F)
    2.  [Q: It seems that there is a 5mm thickness upper limit in my volumes. Is it normal? How can I change this?](#Q:_It_seems_that_there_is_a_5mm_thickness_upper_limit_in_my_volumes._Is_it_normal.3F_How_can_I_change_this.3F)
    3.  [Q. Why in many subjects the insular cortical surface seems so thick? Is the convoluted nature of the Insula that causes that?](#Q._Why_in_many_subjects_the_insular_cortical_surface_seems_so_thick.3F_Is_the_convoluted_nature_of_the_Insula_that_causes_that.3F)
    4.  [Q. Why would the orientation of my scans look wrong after processing my Siemens DICOM files with 'mri\_convert'?](#Q._Why_would_the_orientation_of_my_scans_look_wrong_after_processing_my_Siemens_DICOM_files_with_.27mri_convert.27.3F)
    5.  [Q. What are the sulc and curv overlays (in QDEC) showing us?](#Q._What_are_the_sulc_and_curv_overlays_.28in_QDEC.29_showing_us.3F)
    6.  [Q. How would I put a FreeSurfer output volume and/or segmentation back into the same space as my original anatomical input (native space)?](#Q._How_would_I_put_a_FreeSurfer_output_volume_and.2For_segmentation_back_into_the_same_space_as_my_original_anatomical_input_.28native_space.29.3F)
    7.  [Q. How do I transform coordinates in one space to those in another space (eg, a point on the surface to MNI305 space or to the col, row, slice of a functional volume)?](#Q._How_do_I_transform_coordinates_in_one_space_to_those_in_another_space_.28eg.2C_a_point_on_the_surface_to_MNI305_space_or_to_the_col.2C_row.2C_slice_of_a_functional_volume.29.3F)
    8.  [Q. How can I measure the distance along the cortical surface between two points located on the cortical surface?](#Q._How_can_I_measure_the_distance_along_the_cortical_surface_between_two_points_located_on_the_cortical_surface.3F)
    9.  [Q. The pial surface includes some cerebellum. How can I fix this?](#Q._The_pial_surface_includes_some_cerebellum._How_can_I_fix_this.3F)
    10.  [Q. How do I get the cortical thickness maps for several subjects into the same template space (fsaverage)?](#Q._How_do_I_get_the_cortical_thickness_maps_for_several_subjects_into_the_same_template_space_.28fsaverage.29.3F)
    11.  [Q. How can I get a high resolution atlas of the cortex in Freesurfer?](#Q._How_can_I_get_a_high_resolution_atlas_of_the_cortex_in_Freesurfer.3F)
    12.  [Q. Where can I find V1 labels?](#Q._Where_can_I_find_V1_labels.3F)
7.  [Analysis of FreeSurfer Data](#Analysis_of_FreeSurfer_Data)
    1.  [Q. I am trying to measure the cortical thickness of a specific ROI. How can I do this?](#Q._I_am_trying_to_measure_the_cortical_thickness_of_a_specific_ROI._How_can_I_do_this.3F)
    2.  [Q. I am using QDEC to examine the anatomical differences between two groups of subjects. The surface-based measures I can select are thickness, area, area.pial, sulc, curv, and jacobian\_white. Could anybody tell me what anatomical features the later three (sulc, curv, and jacobian\_white) actually measure?](#Q._I_am_using_QDEC_to_examine_the_anatomical_differences_between_two_groups_of_subjects._The_surface-based_measures_I_can_select_are_thickness.2C_area.2C_area.pial.2C_sulc.2C_curv.2C_and_jacobian_white._Could_anybody_tell_me_what_anatomical_features_the_later_three_.28sulc.2C_curv.2C_and_jacobian_white.29_actually_measure.3F)
    3.  [Q. I am trying to measure the global mean cortical thickness (i.e combined across hemispheres). How would I do this?](#Q._I_am_trying_to_measure_the_global_mean_cortical_thickness_.28i.e_combined_across_hemispheres.29._How_would_I_do_this.3F)
    4.  [Q: How can I get measurements of the lobes (parietal, temporal, frontal, & occipital)?](#Q:_How_can_I_get_measurements_of_the_lobes_.28parietal.2C_temporal.2C_frontal.2C_.26_occipital.29.3F)
    5.  [Q. How would I calculate the total CSF volume?](#Q._How_would_I_calculate_the_total_CSF_volume.3F)
    6.  [Q. What is the unit measure of mean curvature and Gaussian curvature?](#Q._What_is_the_unit_measure_of_mean_curvature_and_Gaussian_curvature.3F)
    7.  [Q. I want to run make\_average\_subject in order to prepare my data for GLM analysis, which file should I specify for the -xform flag, and what are the differences between my options?](#Q._I_want_to_run_make_average_subject_in_order_to_prepare_my_data_for_GLM_analysis.2C_which_file_should_I_specify_for_the_-xform_flag.2C_and_what_are_the_differences_between_my_options.3F)
    8.  [Q. What goes into the calculation of subcortical volume? We have tried adding volumes of individual subcortical areas but the total does not equal the subcortical volume provided by aseg. Is the subcortical volume calculation accurate?](#Q._What_goes_into_the_calculation_of_subcortical_volume.3F__We_have_tried_adding_volumes_of_individual_subcortical_areas_but_the_total_does_not_equal_the_subcortical_volume_provided_by_aseg.__Is_the_subcortical_volume_calculation_accurate.3F)
    9.  [Q. How would you perform a power analysis for a whole brain group comparison QDEC analysis?](#Q._How_would_you_perform_a_power_analysis_for_a_whole_brain_group_comparison_QDEC_analysis.3F)
    10.  [Q. How can I get the volume of the different lobes of the brain (occipital, parietal, temporal, etc) ? White matter and gray matter? Labels ?](#Q._How_can_I_get_the_volume_of_the_different_lobes_of_the_brain_.28occipital.2C_parietal.2C_temporal.2C_etc.29_.3F_White_matter_and_gray_matter.3F_Labels_.3F)
    11.  [Q. Why do I get different results when scanning the same person twice?](#Q._Why_do_I_get_different_results_when_scanning_the_same_person_twice.3F)
8.  [FreeSurfer & Matlab](#FreeSurfer_.26_Matlab)
    1.  [Q. How can I use the Freesurfer Matlab commands if I have a copy of Matlab installed on a Windows machine?](#Q._How_can_I_use_the_Freesurfer_Matlab_commands_if_I_have_a_copy_of_Matlab_installed_on_a_Windows_machine.3F)
    2.  [Q. Can I load FreeSurfer output in Matlab?](#Q._Can_I_load_FreeSurfer_output_in_Matlab.3F)
    3.  [Q. How can I make a histogram of cortical thickness?](#Q._How_can_I_make_a_histogram_of_cortical_thickness.3F)
    4.  [Q. How can I obtain the thickness of each vertex, and how can you identify which structure each vertex belongs to?](#Q._How_can_I_obtain_the_thickness_of_each_vertex.2C_and_how_can_you_identify_which_structure_each_vertex_belongs_to.3F)
9.  [FreeSurfer GUI](#FreeSurfer_GUI)
    1.  [Q. How can I troubleshoot rendering problems when using TKsurfer?](#Q._How_can_I_troubleshoot_rendering_problems_when_using_TKsurfer.3F)

## General

### Q. How can I help this FAQ?

A: If you are able to edit pages, go ahead! If you don't have permission to write on the Wiki, send an e-mail to ppj at netfilter dot com dot br

### Q. What are the advantages of FreeSurfer over VBM?

A:

1.  FS uses geometry to do inter-subject registration, which experience has shown results in a much better matching of homologous cortical regions than volumetric techniques.
2.  FS allows you to look at the two components of volume separately (thickness and surface area). It has been found that these two do not necessarily track one another, and in the worst case where one is increasing and the other decreasing the volume change can be 0.
3.  The target that FS uses for registration (the white matter surface geometry) is completely invariant to gm atrophy, so gm changes won't result in a different registration.

### Q. How do I know the version of FreeSurfer I'm running?

A: Run:

-   recon-all -version

### Q. Is the FreeSurfer source code available?

A: Yes, the source code is accessible via [GitHub](/fswiki/GitHub).

It is also recommended that you subscribe to the freesurfer mailing [list](http://mail.nmr.mgh.harvard.edu/mailman/listinfo/freesurfer) to post questions and monitor solutions from other users.

---

## Computing

### Q. How long does it take to finish a reconstruction?

A: It depends on your processor speed and machine performance (notice that dual/quad/hex core or hyperthead won't speed up one analysis significantly), give a look at the link below in the section "Step-wise directives": [http://surfer.nmr.mgh.harvard.edu/fswiki/recon-all](http://surfer.nmr.mgh.harvard.edu/fswiki/recon-all)

Also you can contribute to our running time statistics: [https://surfer.nmr.mgh.harvard.edu/fswiki/ReconAllRunTimes](https://surfer.nmr.mgh.harvard.edu/fswiki/ReconAllRunTimes)

### Q. How can I reduce the time of recon-all in a group of patients?

A: [FreeSurfer](/fswiki/FreeSurfer) run its process in a non-parallel environment, so you won't have benefit from a dual/quad/hex core machine for a single case analysis. However if you have many cases you can start two [FreeSurfer](/fswiki/FreeSurfer) recon-all process in the same machine and theoretically you can reduce by half the time to analyze your group of cases. A similar procedure can also be used in quad/hex-core environment. Note that to take benefit of a multi-core environment you need to use a SMP kernel in your OS.

### Q. I want to use freesurfer to quantify cortical thickness, and I want to use the software under Linux. What equipment for computer do you recommend?

This answer requires constant updates:

**For Best Performances:**

Use a multi-Core processor Intel (a **i7-900 or newer** series processor or **Xeon 6500/7500** Series)

Install at Least 8GB of Memory

If you prefer **AMD** you can use:

**AMD Opteron** 12-Core or **Phenon II X6**

Other alternative much more expensive is: [Mac Pro](http://www.apple.com/macpro/) with 12 cores and 16GB RAM.

The number of cores is roughly the number of studies you can process simultaneously. Notice that each process will take 20-24 hrs.

Keep in mind that you need to use the fastest memory in order to achieve maximum benefit from multi-core architecture.

### Q. Is it possible to run FreeSurfer in Ubuntu Linux?

A: Yes. Ubuntu Linux is basically a Debian distro, so you should use [FreeSurfer](/fswiki/FreeSurfer) RH9 version. Depending on your video card you should disable the DRI using the option NoDRI in the Device section of your X configuration file. Notice that in older Ubuntu version there's a bug that prevents NoDRI from working.

### Q. Could I run multiple instances of Freesurfer (on my virtual box)?

A: Yes, it is certainly possible (even advisable) to run more than one copy of Freesurfer on a machine. It depends on how many processor cores you have. You'll need at least 2Gb per process if not 3Gb, one core per process. It may be possible to run one process using 1Gb if you use the 'no-gcut' flag. Open one terminal window for each instance of [FreeSurfer](/fswiki/FreeSurfer), using serperate commands in each terminal window. When running four individual recon-all jobs on four cores, we have found that they will all complete in about 110% of the time of a single run.

When using a virtual box, assign N-1 cores to your virtual box, where N is the total number of processor cores you have, along with at least (N-1) x 2Gb of RAM.

---

## Acquisition

### Q. Is it recommended that people use memprage? How are they analyzed? Just sqrt sum sqr of the echoes? Or is there something more elaborate?

A: Yes, particularly for longitudinal. The increased bandwidth makes a huge difference in being able to register across time. And at the moment we do use the rms. An optimal combo would maybe be a tiny bit better, but probably not much difference.

### Q. Are there suggested scan sequences which you recommend I use with Freesurfer?

A: Yes, Custom multiecho sequences for Siemens scanners are [available](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki?action=AttachFile&do=get&target=FreeSurfer_Suggested_Morphometry_Protocols.pdf) from the Martinos Center. The multiecho FLASH is available as a standard sequence on the Siemens platform and we distribute a slightly modified version that makes it more convenient to set up the echo timing and allows a little more flexibility w.r.t. geometry and spoiling but this isn't critical. We also distribute a multiecho version of the MPRAGE sequence that isn't a product sequence yet.

We are happy to send you binaries but MGH and Siemens requires that you sign a "C2P" agreement, which is an indemnification document, before we can provide you with the sequences and protocols for free.

### Q. Is it possible to analyze clincial structural MRI exams with help of Freesurfer?

A: Yes, if the resolution is around 1mm, it should be possible. If the resolution is greater than 1.3mm, then surfaces will probably not be valid, but subcortical structures might be valid.

---

## Processing/Re-processing Data in FreeSurfer

### Q. Can I run some cases in my dataset using one version of FreeSurfer and others using a different version of FreeSurfer?

A: No, mixing versions is never a good idea as results are expected to differ, if only slightly. The same version of [FreeSurfer](/fswiki/FreeSurfer) should be used to process all cases within a dataset. Another consideration is that someone editing data run with an older version of [FreeSurfer](/fswiki/FreeSurfer) will probably have more edits to do than if the same case was run with the most recent version.

If you are sourcing the stable or dev version of [FreeSurfer](/fswiki/FreeSurfer) from within the NMR center, you are strongly encouraged to created a frozen copy of [FreeSurfer](/fswiki/FreeSurfer) for your study. To do that, just download the public distribution from our site and install it in your SUBJECTS\_DIR or some other project-appropriate place.

### Q. How to run recon-all in a ssh terminal

A: This is tricky, because recon-all spawns many process and redirect I/O to the terminal that opened it. Run

-   **recon-all -s subjid -all > /dev/null 2>&1 </dev/null & disown -a**
    

### Q. I had a \[Power Outage|Computer Failure|Spilled coffee on computer|etc\], how can I resume the recon-all?

A: You can try

recon-all -make all -s subject

Also, depending on your version, there might be a file in the scripts directory called "[IsRunning](/fswiki/IsRunning)". You should delete this if it is there.

### Q. I have a subject which has been running for a really long time in recon-all, how can I tell if there is something wrong?

A: Assuming you have processed other subjects in considerably less time, this probably means that there is a giant defect that will not be corrected properly (eg. cerebellum or skull attached). You should check the ?h.inflated.nofix or ?h.orig.nofix surfaces for any large defects. If you load the filled.mgz you should be able to see whether the cerebellum is still attached, and if so you would want to edit the wm.mgz. Also, verify that the pons and corpus collosum were properly detected.

### Q. I have already skull-stripped data. Can I submit it to recon-all?

A: If your skull-stripped volume does not have the cerebellum, then no. If it does, then yes, however you will have to run the data a bit differently.

First you must run only -autorecon1 like this:  
**recon-all -autorecon1 -noskullstrip -s <subjid>**

Then you will have to make a symbolic link or copy T1.mgz to brainmask.auto.mgz and a link from brainmask.auto.mgz to brainmask.mgz. Finally, open this brainmask.mgz file and check that it looks okay (there is no skull, cerebellum is intact; use the sample subject **bert** that comes with your FreeSurfer installation to make sure it looks comparable). From there you can run the final stages of recon-all:  
**recon-all -autrecon2 -autorecon3 -s <subjid>**

### Q. I made white matter and pial edits to my volume. Do I need to run -autorecon2-wm and when that is finished run -autorecon2-pial?

A: No. If you made both white matter and pial edits, you only need to run -autorecon2-wm which is higher up in the processing stream (before the steps of -autorecon2-pial). By running -autorecon2-wm, it will perform the steps necessary to fix a white matter edit and then all the remaining steps in -autorecon2 including those steps that -autorecon2-pial would run. The [OtherUsefulFlags](/fswiki/OtherUsefulFlags) wiki shows the hierarchy of the -autorecon2 flag shortcuts (-autorecon2-cp starts before -autorecon2-wm which starts before -autorecon2-pial). In general, you should start the processing stream at the earliest step where you made an manual intervention and the rest will be taken care of. Don't forget to run -autorecon3!

### Q. One of my cases doesn't have the cerebellum so I adjusted the watershed threshold to fix it. However, at one threshold, the cerebellum is still not included, and at the next the entire skull is there. What should I do?

A: Removal of cerebellum is always bad and must be fixed (cerebellum is included in the subcortical segmentation portion and is needed for a proper atlas alignment). Including skull is not good, but leaving skull is acceptable. The problem being sometimes the wm seg catches skull. So make adjustments till you get cerebellum, then just see what happens with the surfaces given remaining skull, and edit out skull in brainmask.mgz if it hurts it.

For the command line below, try it with and without the -no-wgcaatlas flag. Generally the -wsthresh only needs to be varied.

-   **recon-all -skullstrip -wsthresh 35 -clean-bm -no-wsgcaatlas -subjid subjid**
    

If that still doesn't work, try using the multistrip command with the watershed method. This will give an output of 4 sets of different thresholds each for the orig, nu, and T1 volume. You can choose the best one from the set and copy it to brainmask.auto.mgz and run the last step of -skullstrip. More info can be found here: [http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/SkullStripFix](http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/SkullStripFix)

### Q. One or more of the files in a subject's directory was accidentally deleted or has become corrupted. How do I recreate the missing file(s)?

A: You will need to rerun the recon-all step in which that file is first created. For example, to recreate the norm.mgz volume you would need to run recon-all -canorm -s <subjid>. Click [here](/fswiki/ReconAllTableStableV5.1) to find out in which step a certain file is created in the version 5.3 recon-all process flow.

---

## Common Error messages

### Q. Help! I got this error message: "mri\_watershed error: GLOBAL region of the brain empty!" - what should I do?

A: Run this:  
**recon-all -skullstrip -no-wsgcaatlas -s <subjid>**

If that goes through without error, you can finish processing your data by running:  
**recon-all -autorecon2 -autorecon3 -s <subjid>**

### Q. I get an error message from the Talairach Failure Detection. What does this mean?

A: In certain versions of FreeSurfer, the talairach failure detection is too conservative so this may not be a problem. First, you will want to check the talairach transform to make sure it looks okay. Directions on how to do that are here: [https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Talairach](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Talairach)

Essentially, you want to use the command:

tkregister2 --mgz --s <subjid> --fstal

and see if the green lines line up with the anatomy of the blurry brain image. If so, then you can run this subject as you did before, just add -notal-check to your command. For example, **recon-all -all -s subjid -notal-check**. If the green lines do not line up well with the anatomy, you will want to follow directions on the wiki page mentioned above to fix it. If the images you passed to recon-all are in Analyze format, verify that the orientation is correct.

### Q. I get an error during the mri\_ca\_label step while running recon-all. The last thing it says is: "saving intensity scales to aseg.auto\_noCCseg.label\_intensities.txt". What's wrong?

A: This is a bug in v.4.5. A fixed mri\_ca\_label can be downloaded from here:  
[ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/misc/linux-centos4\_x86\_64/](ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/misc/linux-centos4_x86_64/)

copy it your $FREESURFER\_HOME/bin

We would advise rerunning all subjects with this fixed version.

### Q. I get an error during the Talairach transform step when running recon-all on ANALYZE images. Why is this happening?

A: Images in the ANALYZE format do not retain orientation information (left/right). You can bypass the Talairach check by including the '-notal-check' flag in your recon-all command. Alternatively, you can specify the orientation (neurological or radiological) using mri\_convert. Run 'mri\_convert --help' to get info on specifying volume orientation in the description section. Lastly, you can manually register your brain volume in Talairach space by following this [tutorial](/fswiki/FsTutorial/Talairach).

---

## FreeSurfer Output Questions

### Q. The surfaces near the medial wall, hippocampus, and amygdala aren't accurately following the structures there. How can I fix this?

A: The good news is you don't have to! These areas are generally unreliable for a thickness study so you would want to exclude them from your analysis. If you use glmfit, it calls the ?h.cortex.label file in order to determine thickness. This file automatically has set these areas to zero so they will not be included in your analysis. To see what area ?h.cortex.label excludes you can load it in tksurfer on top of the inflated surface. If you have tkmedit open at the same time for the same subject, you can use the Go To Saved Point function to make sure areas of concern are in this excluded section. \*Note: If you are using a FreeSurfer version older than 4.3.0, the excluded region includes the insula. If you are using an analysis program other than glmfit, just be sure to use the ?h.cortex.label file to get your thickness measurements.

Several reasons make it difficult to generate pial/wm surfaces in the medial temporal lobe area. This region tends to be furthest away from the coils receiving the MR signal, potentially late to myelinate in individuals under 20 years old, very thin white matter in general, and is in close proximity to regions of susceptibility.

The picture below shows the ?h.cortex.label (outlined in yellow) over the ?h.aparc.annot. Notice how the ?h.cortex.label includes some of the ?h.unknown.label:  
![cortex_label_over_aparc.jpeg](/fswiki/UserContributions/FAQ?action=AttachFile&do=get&target=cortex_label_over_aparc.jpeg "cortex_label_over_aparc.jpeg")

As always, use the example subject **bert** that comes with the FreeSurfer installation to see what we define as acceptable surfaces.

### Q: It seems that there is a 5mm thickness upper limit in my volumes. Is it normal? How can I change this?

A: We did this to prevent noncortical regions such as the basal ganglia from corrupting the thickness measure through averaging. With the ?h.cortex.label it is probably no longer needed, however you can use mris\_thickness -max <max thick> to generate a thickness with a different max. Take a look in the example below:  
  
**mris\_thickness -max 10 bert lh newlh.thickness**  
  
The file **newlh.thickness** will be created inside the surf directory of your subject. But we don't think the true thickness is ever that much except in pathological cases like dysplasia and other disorders of cortical development.

### Q. Why in many subjects the insular cortical surface seems so thick? Is the convoluted nature of the Insula that causes that?

A: It's not the convoluted nature of the Insula. It's the fact that extreme capsule is so thin that it frequently isn't very apparent on MR, and so there appears to be continuous gray matter from the basal ganglia into the cortex. We think version 4.0 fixes this.

### Q. Why would the orientation of my scans look wrong after processing my Siemens DICOM files with 'mri\_convert'?

A: It can be misleading to check orientation using FSLVIEW because it orients volumes based on the way they are on disk so you often get things looking pretty strange (e.g., upside-down). FSLVIEW does dispaly little letters to indicate what it thinks the orientation is, so if you stick to those, then you can properly judge whether the orientation is correct.

### Q. What are the sulc and curv overlays (in QDEC) showing us?

A: The 'sulc' conveys information on how far removed a particular vertex point on a surface is from a hypothetical "mid-surface" that exists between the gyri and sulci. This surface is chosen so that the "mean" of all these displacements is zero. The 'sulc' gives a indication then of linear distance and displacements: how "deep" and how "high" are brain folds

In [FreeSurfer](/fswiki/FreeSurfer), gyri have negative 'sulc' values, are colored green, and indicate how far "down" a point has to travel to reach this "mid-surface". Sulci have positive 'sulc' values, are colored red, and indicate how far "up" a point needs to travel to reach the mid-surface.

The 'curv' conveys information on the curvature (not distance) at a specific vertex point. The color conveys the sign, and is just an arbitrary choice. The sharper the curve, the higher the value (positive or negative). Areas with positive curvature, are colored red, and correspond to curvatures in sulci, i.e. curving "up". Areas with negative curvature are colored green, and correspond to curves pointing "down", i.e. gyri.

So, in a nutshell, the difference is that the 'curv' files contain information about curvatures, and the 'sulc' files contain information about displacement.

### Q. How would I put a FreeSurfer output volume and/or segmentation back into the same space as my original anatomical input (native space)?

A: Please see directions on how to do this [here](http://surfer.nmr.mgh.harvard.edu/fswiki/FsAnat-to-NativeAnat), and also on this page [http://surfer.nmr.mgh.harvard.edu/fswiki/CoordinateSystems](http://surfer.nmr.mgh.harvard.edu/fswiki/CoordinateSystems)

### Q. How do I transform coordinates in one space to those in another space (eg, a point on the surface to MNI305 space or to the col, row, slice of a functional volume)?

A: Directions on how to do this are on this page: [http://surfer.nmr.mgh.harvard.edu/fswiki/CoordinateSystems](http://surfer.nmr.mgh.harvard.edu/fswiki/CoordinateSystems)

### Q. How can I measure the distance along the cortical surface between two points located on the cortical surface?

A: There is a tool which allows you to do this called 'mris\_pmake'. Please read the associated help file for details on how to use it ('mris\_pmake --help').

### Q. The pial surface includes some cerebellum. How can I fix this?

A: This fix only works for v4.3 and up. If you are using an earlier version, please contact us for help.

In order to fix this problem, you will have to edit the brain.finalsurfs.mgz (and **not** the brainmask.mgz). Remove the parts of the cerebellum that are affecting the surfaces. Save your changes and then run:  
recon-all -make all -s subjid

### Q. How do I get the cortical thickness maps for several subjects into the same template space (fsaverage)?

A: Include the '-qcache -measure thickness' flags in your recon-all command for each subject. This will create files in the /surf directory which sample the thickness data at different smoothing levels onto the fsaverage subject space. If the '-measure' flag is not included, all cortical measurements will be sampled onto fsaverage and smoothed (thickness, sulc, area, curv, etc.).

### Q. How can I get a high resolution atlas of the cortex in Freesurfer?

A: This can be accomplished using 'mris\_divide\_parcellation'. You can pass your preferred max area of a parcellation and it will keep subdividing along the primary eigen-axis until no units are above that surface area.

### Q. Where can I find V1 labels?

A: V1 labeling is produced by default in recon-all as part of the Brodmann area set (located in ../fsaverage/label/?h.V1.label). Those labels are described [here](http://surfer.nmr.mgh.harvard.edu/fswiki/BrodmannAreaMaps). The Hind's V1 labeling method must be run seperately by adding the '-label-v1' flag to your recon-all command:

recon-all -all -s bert -label-v1

The accuracy of the Hinds and Fischl V1 labeling method compared to retinotopy depends under what conditions the retinotopy is carried out (field strength, # of coils elements, voxel size, etc.). In our comparision, the folding patterns predict the border location to about 2.5mm, which is probably better than you can get with retinotopy. (click [here](http://surfer.nmr.mgh.harvard.edu/fswiki/RetinotopyStimuli) for tips on creating retinotopy stimuli)

---

## Analysis of FreeSurfer Data

### Q. I am trying to measure the cortical thickness of a specific ROI. How can I do this?

A: You can save the ROI to a label file and then use:  
  

-   **mris\_anatomical\_stats -l <label file>**
    

### Q. I am using QDEC to examine the anatomical differences between two groups of subjects. The surface-based measures I can select are thickness, area, area.pial, sulc, curv, and jacobian\_white. Could anybody tell me what anatomical features the later three (sulc, curv, and jacobian\_white) actually measure?

  
**sulc** = "average convexity" from our 1999 reconII paper([https://surfer.nmr.mgh.harvard.edu/ftp/articles/fischl99b-recon2.pdf](https://surfer.nmr.mgh.harvard.edu/ftp/articles/fischl99b-recon2.pdf)).  
Essentially measures the depth/height of each point above the average surface.  
**curv** = smoothed mean curvature.  
**jacobian\_white** = the jacobian of the spherical transform. Measures the amount of distortion needed to warp a subject into register with the atlas.  
You might want to look at the slides downloadable from the top of this page:  
  
[http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial](http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial)  
which contain pictures showing the meaning of 'curv' and 'sulc'.  

### Q. I am trying to measure the global mean cortical thickness (i.e combined across hemispheres). How would I do this?

A: One suggestion is to use the surface area of each hemisphere as the weighting factor. In which case the global mean thickness including both hemispheres would be given by:

bh.thickness = ( (lh.thickness \* lh.surfarea) + (rh.thickness \* rh.surfarea) ) / (lh.surfarea + rh.surfarea)

If you use the values in the ?h.aparc.stats, it already factors out the 'unknown' region, so you don't have to do it yourself.

### Q: How can I get measurements of the lobes (parietal, temporal, frontal, & occipital)?

A: You can either use the PALS\_B12 atlas (mapped to fsaverage in v5.0) or create your own following the directions on the [CorticalParcellation](/fswiki/CorticalParcellation) wiki.

### Q. How would I calculate the total CSF volume?

A: You can add up the various ventricular structures to get total ventricular volume, but we don't segment sulcal CSF, since it's not distinguishible from bone on a T1-weighted MRI.

### Q. What is the unit measure of mean curvature and Gaussian curvature?

A: See these wiki pages for more info: [Mean curvature](/fswiki/MeanCurvature), [Gaussian curvature](/fswiki/GaussianCurvature)

### Q. I want to run make\_average\_subject in order to prepare my data for GLM analysis, which file should I specify for the -xform flag, and what are the differences between my options?

A: Your typical options are talairach.lta, talairach.xfm, and talairach.m3z. The .lta and .xfm are linear transforms to a Talairach coordinate system. The .m3z is a non-linear morph and will give you a much higer anatomical resolution.

### Q. What goes into the calculation of subcortical volume? We have tried adding volumes of individual subcortical areas but the total does not equal the subcortical volume provided by aseg. Is the subcortical volume calculation accurate?

A: The aseg.stats file takes into account partial voluming which is not taken into account when you simply sum up the subcortical structures because some of those structures will be partially volumed with white matter.

### Q. How would you perform a power analysis for a whole brain group comparison QDEC analysis?

A: For the power analysis, you need four things:

1.  Effect Size
2.  Number of Subjects
3.  Target False Positive Rate (alpha)
4.  Target False Negative Rate (beta)

Given any 3, you can compute the 4th. You can get the Effect Size from the output of the QDEC analysis. Each analysis creates a GLM directory, and there is a directory for each contrast in the GLM dir. In the contrast dir, you will find several files, but the important ones for this are the gamma.mgh and the gammavar.mgh. The gammavar is the square of the error bar (ie, t=gamma/sqrt(gammavar)). The gamma will not change as you add subjects (at least in expectation). The gammavar will drop linearly with the number of subjects (again in expectation). The effect size will then be gamma/sqrt(gammavar\*Npilot), where Npilot is the number subjects in the pilot study. In a new study with Nnew subjects, the expected t will be tnew = gamma/sqrt(gammavar\*Npilot/Nnew).

### Q. How can I get the volume of the different lobes of the brain (occipital, parietal, temporal, etc) ? White matter and gray matter? Labels ?

A: For V5.0 and later, you can run mri\_annotation2label with --lobesStrict to get a lobe annotation. If that definition of "lobes" is good for you, then you can run mris\_anatomical\_stats to get the volume for each lobe. For versions prior to 5.0, you can use mri\_annotation2label to break the labels apart, then use mri\_mergelabels to combine the individual labels into lobe labels, then use mris\_label2annot to create a lobe annotation, then use mris\_anatomical\_stats.

### Q. Why do I get different results when scanning the same person twice?

A: There are a variety of sources of variance. First there are some reasons that affect the images. Different looking images will of course affect the structural estimates. The second set of reasons is related to random noise and processing bias.

**a) Acquisition**

a) 1. *Head Motion* during acquisition changes the image and results in smaller GM estimates (even for images that pass QC)  
[http://reuter.mit.edu/publications/pid/reuter-motion14](http://reuter.mit.edu/publications/pid/reuter-motion14)  
[http://reuter.mit.edu/publications/pid/tisdall15](http://reuter.mit.edu/publications/pid/tisdall15)

a) 2. *Hydration levels* affect the image and e.g. GM estimates  
[http://reuter.mit.edu/publications/pid/biller15](http://reuter.mit.edu/publications/pid/biller15)

a) 3. *Different head positions* can cause large differences if images are not gradient unwarped (depending on your hardware these effects can be small or large). Also there is of course noise in the images which can lead to different results.

a) 4. *Different person*: sometimes errors in the de-identification (annonymization) pipeline can causes images with the same subject id to come from different subjects. Also people sometimes send a sibling or friend to a follow-up visit (in order to complete the study and get paid, if they cannot come themselves).

**b) Processing**

b) 1. Different *noise* or small changes in the image can trigger processing to do different things (e.g. small skull strip failure, different surface placement, e.g. one time including dura the other time not). Small changes can accumulate. This can produce arbitrary large changes in a single subject. It can be reduced/fixed via manual edits.

b) 2. *Processing bias*, for example, mapping the follow-up to baseline (which some people do as a pre-processing step), is problematic as follow-ups get interpolated (which looks like smoothing) and so you introduce a change to some of your images (the follow-up only), biasing your measurements of change. See  
[http://reuter.mit.edu/publications/pid/reuter-long12](http://reuter.mit.edu/publications/pid/reuter-long12)  
[http://reuter.mit.edu/publications/pid/reuter-bias11](http://reuter.mit.edu/publications/pid/reuter-bias11)  
This problem (and some of b.1) can be improved by using the longitudinal pipeline in [FreeSurfer](/fswiki/FreeSurfer) to analyze your data:  
[https://surfer.nmr.mgh.harvard.edu/fswiki/LongitudinalProcessing](https://surfer.nmr.mgh.harvard.edu/fswiki/LongitudinalProcessing)

Finally note, that you cannot trust individual cortical thickness values. People usually run studies comparing 10 or 15 subjects per group. There can always be individual outliers. Manual checking and editing can fix some of that, but not all. Especially effects from motion or hydration cannot be removed.

---

## FreeSurfer & Matlab

(In the directory '$FREESURFER\_HOME/matlab' you will find several Matlab-based scripts for reading and writing surface- and volume-based data generated in freesurfer.)

### Q. How can I use the Freesurfer Matlab commands if I have a copy of Matlab installed on a Windows machine?

A: You can try to transport files from Linux to Windows which will be tedious and things may not work properly. Alternatively, you could install Matlab for Linux or you can try using Octave (a kind of GNU Matlab for Linux).

### Q. Can I load FreeSurfer output in Matlab?

A: If you write it as .mgz format then load\_mgh (or MRIread) will read it

### Q. How can I make a histogram of cortical thickness?

A: In Matlab you can use the read\_curv() function, as in the example below.  
  

-   **thick = read\_curv ('/usr/local/freesurfer/subjects/bert/surfer/lh.thickness');  
    hist (thick,100);**  
      
    Notice that there are many zero values that refer to areas where there's no cortical surface. The best procedure is to create a new array without the zero values and then make the histogram.
    

### Q. How can I obtain the thickness of each vertex, and how can you identify which structure each vertex belongs to?

A: You will need to use the read\_curv() function to get the thickness estimates, and use the read\_annotation() function to assign each index in the surface vector to a specific structure. You can then match up corresponding indices in the the thickness vector and the structure vector to determine the thickness and structure label for each vertex.

---

## FreeSurfer GUI

### Q. How can I troubleshoot rendering problems when using TKsurfer?

A: Please refer to [TksurferDisplayProblems](/fswiki/TksurferDisplayProblems)