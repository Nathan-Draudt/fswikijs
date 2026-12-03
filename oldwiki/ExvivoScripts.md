#acl ExvivoGroup:read,write,delete,revert All:
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/Exvivo-Scripts.aspx
----
<<BR>>
<<BR>>

'''Index''' <<TableOfContents>>
= Ex-vivo Scripts =
Below are a description of all exvivo scripts, where they are located, and links to pages that reference them
Most scripts are located here:
{{{
/autofs/space/rock_004/users/hires/scripts
}}}
Scripts pertinent to Exvivo Recons are thoroughly documented on ExvivoRecons
== Convert dicoms ==
(the names say which type of scan the script will convert
 ''for any script you will have to change the dicom names and the names of the outputs''
 * convert_AFI.csh
 * convert_dicom_MEF_KH.py
 * convert_dicom_mef_phase_KH.py
 * convert_dicoms.csh
 * convert_dicoms_ECscan.csh
 * convert_dicoms_ECscan_multiflip.csh
 * convert_dicoms_ECscan_multifil_phase,csh
 * convert_lowresdicoms.csh
 * convert_mef_sol.csh
 * convert_phase.csh
 * convert_sol.csh

== Average runs and Make parameter maps ==
 (the names say which type of scan the script will work with)
  ''for any script you will have to change the dicom names and the names of the ouputs''
 * avg_differents_runs.csh
 * avg_mef_runs_sol.csh
 * avg_runs_ADsamples.csh
 * avg_runs.csh
 * avg_runs_perFA.csh
 * avg_runs_sol.csh
 * make_pmaps.csh: Makes parameter maps with -cubic flag added

== Average runs, register images, and make parameter maps in one step ==
 * robust_register_150um_10_20_30.csh
 * robust_register_150um_all_flips.csh
 * robust_register_1mm_allechoes.csh

== Surface Scripts ==

 * exv_surf_bruce.csh
 * exv_surf_jini.csh
 * /homes/4/fischl/dev/mris_deform/run_layerIV.csh: Generates surface models for layer 4
== Conforming Volumes ==
 * copy_ras_params.csh: This script is needed to copy RAS parameters to other FA volumes before you conform them
== Inferring Architectonics Scripts ==
''Documentation about these scripts (and additional scripts) is found in InferringArchictectonics''
 * map_one_ec.csh
 * map_one_pc.csh
 * map_one_pc_OLD.csh
 * map_one_roi.csh
 * map_label_to_surf.tcl
 * subjects.csh
 * make_average_labels.csh
== New recon scripts ==
''Documentation about these scripts can be found in the document /autofs/space/rock_004/users/hires/scripts/new_recon_scripts/INSTRUCTIONS''
(these scripts are found here: /autofs/space/rock_004/users/hires/scripts/new_recon_scripts)
 * avg.csh
 * close3d.m
 * compute_energy.m
 * compute_label_vals.csh
 * compute_optimal_combo.m
 * compute_optimal_pairwise_weighting.m
 * compute_optimal_weighting.m
 * compute_pairwise_energy.m
 * compute_xform_distance_squared.m
 * dilate3d.m
 * erode3d.m
 * exv_surf_bruce.csh
 * open3d.m
 * orient.csh
 * remove_bright_voxels.m
 * robust_register_1mm_allechoes.csh

''the old scripts are located in the subdirectory /old - they are documented on ExvivoRecons''
== Benner diffusion scripts ==
See also ExvivoDiffusion
 * coreg_exvivo2: Co-registers the data in case of shift over the duration of one scan or excessive eddy-current distortions or to co-register multiple scans
 * fix_exvivo_dti_drift.m: checks and fixes temperature changes
 * run_dtk: processes diffusion data in current folder using DTK.  Assumes that DICOM data from a single series lives in a folder called "dicom" e.g. as prepared using 'smssort3' or DICOM data is already converted to NIFTI when using '-d'  option
== Old segmentation scripts ==
 * ems_getMRFparams.c
 * ems_getMRFparams.m
 * ems_getMRFprior.c
 * ems_getMRFprior.m
 * ems_segment_hires.m
 * run_EMseg_all.csh
 * run_EMseg_one.csh
== scripts that still need documenting ==
 * fix_fv.m
 * mri_pretess_loop.csh
 * preprocess.csh
 * register_flash_runs_hires.csh
 * register_mef_echoes.csh
 * register_mef_runs.csh
 * resample.csh
 * seg.m
