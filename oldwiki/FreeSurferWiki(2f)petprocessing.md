NOTE: This description assumes that you have basic knowledge of FreeSurfer (FS). Please have a look at the description for MR processing with FreeSurfer first. Also you can find more information at http://freesurfer.net/. Videos are also avalable on YouTube at https://www.youtube.com/channel/UCruQerP8aa-gYttXkAcyveA.

=== Preprocessing ===
* Process your structural MRI with FS. '''NOTE:''' Make sure that from now on the environment variable'''SUBJECT_DIR''' is set to where your anatomical analysis is located. *Create the time-weighted sum image of your PET data, i.e. using ''trapz ''in Matlab * Coregister your PET with the FS anatomical analysis using ''bbregister''

 . ''bbregister ''--s <subject> --mov <summed PET> --lta <transform output registration> --init-spm --T2

'''IMPORTANT: '''Verify your registration. The registration cost (first value in <transform>.dat.mincost) should ideally be less than '''0.5'''. If it is not the case, you should have a look at the registration. You can transfer your summed PET image to the MR space using

 . ''mri_vol2vol ''--mov <summed PET> --fstarg --lta <transform> --o <summed PET in MR space>

and use freeview to visualize the coregistration. Note, that you should use the output of ''mri_gtmpvc'' (see below) for your analysis. * Run gtmseg --s ' opt.subj '_GD' on your subject to create the GTM segmentation used by the PET pipeline

 . ''gtmseg ''--s <subject>

NOTE: The information on the GTM segmentation will be saved in ''$SUBJECTS_DIR/<subject>/mri'' * Apply partial volume correction (PVC) to your TACs and extract TAC for reference region and high-binding region using ''mri_gtmpvc'' The basic command is

 . mri_gtmpvc --i <PET TACs> --o <destination> --seg <GTM segmentation> --reg <transform> --auto-mask 8 .001 --default-seg-merge --threads 1  --no-rescale --psf <PSF>

If you do not do PVC, set the point spread function to 0 and specify the additional flags

 . --no-vox-frac-cor --save-input Otherwise, specify the PSF (i.e. ECAT HRRT PSF is 4mm) and specify the PVC method. For region-based voxel-wise (RBV) correction use the flags --rbv --rbv-res 1 and for Muller-Gartner (MG) use --mg 0.01 --mg-ref-cerebral-wm

Additionally, specify the flag --km-ref to define the reference region based on the GTM segmentation number (see ''gtmseg.ctab'' created by ''gtmseg''). i.e. for cerebellum reference region use --km-ref 8 47 If you use MRTM2, define the high-binding region using the flag --km-hb, i.e. * [11C]DASB: regions 10 11 12 13 49 50 51 52 * [11C]SB207145: regions 11 12 13 50 51 52 * [11C]Cimbi-36, [11C]Cumi-101 and [11C]AZ10419369: the whole neocortex, which are regions 1001 to 1003 and 1005 to 1035 for left hemisphere and 2001 to 2003 and 2005 to 2035 for the right hemisphere If you do steady-state modeling, define the flags

 . --ss <Cp> 1000 <decay> --save-input

where Cp is the concentration in plasma and decay is the decay factor.

'''NOTE: '''For steady state, the output from ''mri_gtmpvc'' will be BPp values rather than the PVC corrected TACs. MRTM and MRTM2 at the regional level can be ran using

 . mri_glmfit --y <high-binding TAC> --mrtm1 <reference TAC> <midframe time> --o <destination> --no-est-fwhm --nii.gz mri_glmfit --y <regional TAC> --mrtm2 <reference TAC> <midframe time> <k2'> --o <destination> --no-est-fwhm --nii.gz

'''NOTE:''' k2' is estimated in all cases from running MRTM at the regional level. Similarly, MRTM2 can be ran on TACs t the voxel and vertice-level using

 . mri_glmfit --y <vertice/voxel TAC> --mrtm2 <reference TAC> <midframe time> <k2'> --o <destination> --nii.gz --mask <mask>

Please note that: * Depending on your analysis, you may need to resample your TACs to a different space (volume or surface), this can be done using ''mri_vol2surf''or''mri_vol2vol''. * The GTM regional TACs will be saved in ''gtm.nii.gz'' * The RBV corrected TACs will be saved in ''rbv.nii.gz'' * The PET-MR coregistration corresponding the the ''mri_gtmpvc ''output TACs will be in ''aux.'' You should use these registrations for example when mapping TACs to the surface.
