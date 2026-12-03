[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial previous] | [wiki:Self:fsTutorial/installAndSetup next]

== FreeSurfer Tutorial: Overview ==

The FreeSurfer tools deal with two main types of data: volumetric data (volumes of voxels) and surface data (polygons that tile a surface). This brief tutorial should help you install FreeSurfer on the Mac, and familiarize you with FreeSurfer's volume and surface processing streams, the recommended workflow to execute these, and many of their component tools. The tutorial also describes some of FreeSurfer's tools for registering volumetric datasets, performing group analysis on morphology data, and integrating FSL Feat output with FreeSurfer (overlaying color coded parametric maps onto the cortical surface and visualizing plotted results). After completing the tutorial, you should be able to:

 * perform surface reconstructions;
 * generate subcortical segmentations;
 * fix errors encountered during the volume or surface processing;
 * overlay functional data onto surfaces;
 * perform group analysis of structural (e.g. thickness) and functional data.

The FreeSurfer home page is at: http://surfer.nmr.mgh.harvard.edu

FreeSurfer can be downloaded from: http://surfer.nmr.mgh.harvard.edu/download.html

To join the FreeSurfer mailing list, send mail to majordomo@surfer.nmr.mgh.harvard.edu with the following command in the body of your email message: subscribe freesurfer

For additional information, please visit Graham Wideman's FreeSurfer pages at: http://wideman-one.com/gw/brain/fs/index.htm

== FreeSurfer Tutorial: Process Flow ==
||<rowbgcolor='#80FF80'>'''recon-all step'''||'''Input'''||'''Command Line'''||'''Output'''||
||<bgcolor='#FFFFE0'>none||<bgcolor='#E0E0FF'>file.dcm||<bgcolor='#E0E0FF'>["mri_convert"] file.dcm orig/001.mgz||<bgcolor='#E0E0FF'>orig/001.mgz||
||<|10(bgcolor='#FFFFE0'>["recon-all"] -autorecon1 -subjid subj||
||<rowbgcolor='#E0E0FF'>orig/001.mgz||<|2(>["mri_motion_correct2"] -i orig/001.mgz -i orig/002.mgz -o rawavg.mgz||<|2(>rawavg.mgz||
||<rowbgcolor='#E0E0FF'>orig/002.mgz||
||<rowbgcolor='#E0E0FF'>rawavg.mgz||["mri_convert"] rawavg.mgz orig.mgz --conform||orig.mgz||
||<rowbgcolor='#E0E0FF'>orig.mgz||["mri_convert"] orig.mgz orig.mnc||orig.mnc||
||<rowbgcolor='#E0E0FF'>orig.mnc||(4 iterations of) ["nu_correct"] -clobber nu0.mnc nu1.mnc||nu4.mnc||
||<rowbgcolor='#E0E0FF'>nu4.mnc||["mri_convert"] nu4.mnc nu.mgz||nu.mgz||
||<rowbgcolor='#E0E0FF'>nu.mgz||["talairach2"] subjid -mgz||transforms/talairach.xfm||
||<rowbgcolor='#E0E0FF'>nu.mgz||["mri_normalize"] nu.mgz T1.mgz||T1.mgz||
||<rowbgcolor='#E0E0FF'>T1.mgz||["mri_watershed"] T1.mgz brain.mgz||brain.mgz||
||<-4(rowbgcolor='#FF8080'>Check skullstrip (brain.mgz), talairach (transforms/talairach.xfm), and normalization (brain.mgz or T1.mgz - mean wm voxel value = 110)||
||<|35(bgcolor='#FFFFE0'>["recon-all"] -autorecon2 -subjid subj||
||<rowbgcolor='#E0E0FF'>brain.mgz||<|2(>["mri_em_register"] -mask brain.mgz -p .5 -fsamples fsamples.mgz nu.mgz $GCA transforms/talairach.lta||<|2(>transforms/talairach.lta||
||<rowbgcolor='#E0E0FF'>nu.mgz||
||<rowbgcolor='#E0E0FF'>brain.mgz||<|3(>["mri_ca_normalize"] -mask brain.mgz nu.mgz $GCA transforms/talairach.lta norm.mgz||<|3(>norm.mgz||
||<rowbgcolor='#E0E0FF'>nu.mgz||
||<rowbgcolor='#E0E0FF'>transforms/talairach.lta||
||<rowbgcolor='#E0E0FF'>brain.mgz||<|3(>["mri_ca_register"] -cross-sequence -mask brain.mgz -T transforms/talairach.lta norm.mgz $GCA transforms/talairach.m3z||<|3(>transforms/talairach.m3z||
||<rowbgcolor='#E0E0FF'>transforms/talairach.lta||
||<rowbgcolor='#E0E0FF'>norm.mgz||
||<rowbgcolor='#E0E0FF'>norm.mgz||<|2(>["mri_ca_label"] -cross-sequence norm.mgz transforms/talairach.m3z $GCA aseg.mgz||<|2(>aseg.mgz||
||<rowbgcolor='#E0E0FF'>transforms/talairach.m3z||
||<rowbgcolor='#E0E0FF'>brain.mgz||<|2(>["mri_normalize"] -mask brain.mgz nu.mgz T1.mgz||<|2(>T1.mgz||
||<rowbgcolor='#E0E0FF'>nu.mgz||
||<rowbgcolor='#E0E0FF'>T1.mgz||<|2(>["mri_mask"] T1.mgz brain.mgz brain.mgz||<|2(>brain.mgz||
||<rowbgcolor='#E0E0FF'>brain.mgz||
||<rowbgcolor='#E0E0FF'>brain.mgz||["mri_segment"] brain.mgz wm.mgz||wm.mgz||
||<rowbgcolor='#E0E0FF'>wm.mgz||<|2(>["mri_edit_wm_with_aseg"] wm.mgz aseg.mgz wm.mgz||<|2(>wm.mgz||
||<rowbgcolor='#E0E0FF'>aseg.mgz||
||<rowbgcolor='#E0E0FF'>wm.mgz||<|2(>["mri_fill"] -a ../scripts/ponscc.cut.log -xform transforms/talairach.xfm -segmentation aseg.mgz wm.mgz filled.mgz||filled.mgz||
||<rowbgcolor='#E0E0FF'>aseg.mgz||../scripts/ponscc.cut.log||
||<|2(rowbgcolor='#E0E0FF'>filled.mgz||["mri_tessellate"] filled.mgz 255 ../surf/lh.orig||lh.orig||
||<rowbgcolor='#E0E0FF'>["mri_tessellate"] filled.mgz 128 ../surf/rh.orig||rh.orig||
||<rowbgcolor='#E0E0FF'>?h.orig||["mris_smooth"] ?h.orig ?h.smoothwm||?h.smoothwm||
||<rowbgcolor='#E0E0FF'>?h.smoothwm||["mris_inflate"] ?h.smoothwm ?h.inflated||?h.inflated||
||<rowbgcolor='#E0E0FF'>?h.inflated||["mris_sphere"] -w 0 -inflate -in 200 -q ?h.inflated ?h.qsphere||?h.qsphere||
||<rowbgcolor='#E0E0FF'>?h.qsphere||["mris_fix_topology"] subj ?h||?h.orig||
||<rowbgcolor='#E0E0FF'>?h.orig||["mris_euler_number"] ?h.orig||?h.orig.euler||
||<rowbgcolor='#E0E0FF'>?h.orig||["mris_smooth"] ?h.orig ?h.smoothwm||?h.smoothwm||
||<rowbgcolor='#E0E0FF'>?h.smoothwm||["mris_inflate"] ?h.smoothwm ?h.inflated||?h.inflated||
||<rowbgcolor='#E0E0FF'>brain.mgz||<|3(>["mris_make_surfaces"] -w 0 subj ?h||?h.white||
||<|2(rowbgcolor='#E0E0FF'>?h.orig||?h.pial||
||<rowbgcolor='#E0E0FF'>?h.thickness||
||<rowbgcolor='#E0E0FF'>orig.mgz||<rowspan=3>["mri_surf2vol"] --mkmask --hemi ?h --fillribbon --template orig.mgz --volregidentity subj --outvol ?h.ribbon.mgz||<rowspan=3>?h.ribbon.mgz||
||<rowbgcolor='#E0E0FF'>?h.white||
||<rowbgcolor='#E0E0FF'>?h.pial||
||<-4(rowbgcolor='#FF8080'>Check final surfaces '''["tkmedit]" subj wm.mgz ?h.white brain.mgz'''||
||<|8(bgcolor='#FFFFE0'>["recon-all"] -autorecon3 -subjid subj||
||<rowbgcolor='#E0E0FF'>?h.inflated||["mris_sphere"] -w 0 ?h.inflated ?h.sphere||?h.sphere||
||<rowbgcolor='#E0E0FF'>?h.sphere||["mris_register"] -w 0 -curv ?h.sphere $AvgTif ?h.sphere.reg||?h.sphere.reg||
||<rowbgcolor='#E0E0FF'>rh.sphere||["mris_register"] -w 0 -curv -reverse rh.sphere $AvgTif rh.lh.sphere.reg||rh.lh.sphere.reg||
||<rowbgcolor='#E0E0FF'>lh.sphere||["mris_register"] -w 0 -curv -reverse lh.sphere $AvgTif lh.rh.sphere.reg||lh.rh.sphere.reg||
||<rowbgcolor='#E0E0FF'>?h.sphere.reg||["mrisp_paint"] -a 5 $AvgTif#6 ?h.sphere.reg ?h.avg_curv||?h.avg_curv||
||<rowbgcolor='#E0E0FF'>?h.sphere.reg||["mris_ca_label"] -t $CPAnnotTable subj ?h sphere.reg $CPAtlas ?h.aparc.annot||label/?h.aparc.annot||
||<rowbgcolor='#E0E0FF'>?h.aparc.annot||["mris_anatomical_stats"] -f scripts/?h.aparc.stats -b -a label/?h.aparc.annot subj ?h||scripts/?h.aparc.stats||
