#acl ExvivoGroup:read,write,delete,revert All:

= Aseg Optimization =

''Author: Xiao Han (see also: XiaoNotes)''
----
The subcortical segmentation is a complicated method, and involves many free parameters that need to be optimized.

The goal of the optimization is to get more accurate and more reliable subcortical segmentations. Note that the subcortical segmentation uses a probabilistic brain atlas. As a result, parameter optimization may need be repeated when the atlas is changed. In addition, parameter optimization may also be needed for the atlas training and generation stages.

So far, our top priority is to optimize the free parameters for more accurate subcortical segmentation, where accuracy is evaluated against available manual segmentations. Currently, 27 data sets are used as the main test data sets, which involves 14 subjects scanned on a GE scanner and 13 subjects scanned on a Siemens scanner. This data also allow us to test the accuracy and robustness of the method for data acquired across different scanner platforms.

After aseg is performed for each subject, its accuracy is evaluated for 14 major subcortical structures (in each hemisphere). For each structure, the overlap between the automated and the manual segmentation is found and the DICE coefficient computed. DICE coefficient is one type of similarity measure that is often used in validation studies. For a given structure or label, the DICE coefficient is computed as the ratio of the size (volume) of the overlapped region (between the auto- and manual- segmentation) and the average size (volume) of the auto- and the manual- segmentations of the given label.  Another popular similarity measure is known as the  Jaccard coefficient, which can also be used.

The following information is intended for NMR users:

 1. The 27 test data sets are stored under /space/freesurfer/subjects/atlases/aseg_test. The subjects are listed under subject.csh in the "scripts" directory. The "seg.mgz" volume in each subject's mri directory is the manual segmentation ("manual_seg.mgz" is a copy of seg.mgz).

 2. "create_and_compare_aseg.csh" is an example script for the subcortical segmentation and DICE coefficient computation. The segmentation procedure is the same as the standard -subcortseg in FreeSurfer, but the atlas used and the parameter settings may be different.

 3. The summary of some previous test results can be found under the directory "/space/freesurfer/subjects/atlases/aseg_test/aseg_test_results/".
Under this directory, "tabular_results.csh" is a script for putting together the DICE coefficient results from those tests. "show_results.m" is a matlab script that can be used to visualize and compare the accuracy of various runs (it displays in bar-plots the mean DICE coefficient and its std from the tabulated tests). The script "show_label_all_subjects" compares the accuracy for individual structures. These matlab scripts also save the plots in tiff images. Some images from previous experiments can be found under the same directory. If new tests are performed, "tabular_results.csh" will reference the file 'test_run_ids' to determine which prior test run to use in the matlab displays.  'test_run_ids' is appended by 'scripts/run_aseg_tests.csh' (see AsegTestNotes).  The matlab scripts can then be run to compare the new results with the previous ones.

The optimization we ran so far mainly concerned about some parameters for the nonlinear registration algorithm "mri_ca_register". It's found that
2.0 is optimal for "-smoothness", 0.1 is optimal for "-dist", and 0 is optimal for "-scale_smoothness".

The same test data sets also helped us developing a new cross-sequence intensity normalization procedure, as implemented in the "-align" option in mri_ca_regsiter and mri_ca_label. The new procedure further improves the segmentation accuracy when applying a given atlas to data acquired using a different imaging sequence or scanner platform, and works more robustly than the old "-cross-sequence" option.

See also AsegTestNotes
