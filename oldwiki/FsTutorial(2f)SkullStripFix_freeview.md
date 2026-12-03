[[FsTutorial|top]] | [[FsTutorial/TroubleshootingData|previous]]

= Fixing a bad skull strip =
 * To follow this exercise exactly, be sure you've downloaded the [[FsTutorial/Data|tutorial data set]] before you begin.  If you choose not to download the data set you can follow these instructions on your own data, but you will have to substitute your own specific paths and subject names.

Occasionally, the skull stripping step either removes more than just the skull, causing part of the brain to be removed as well, or too little, leaving behind portions of the skull. In most cases, both of these problems need to be corrected before continuing to the next step, either by manually editing the volumes or by adjusting input parameters to the skull stripping step, and running the skull strip again until a good result is obtained. However, if portions of the skull are left behind but they do not affect the pial  or white surface (as the image below suggests), this is not considered  to be an error. The red arrow indicates a portion of dura and skull that  were not removed during the skull stripping step.

Often the sagittal view reveals skull strip failures.  Note that the inflated 3D surface is a less reliable gauge of skull strip failure unless large portions of the brain are missing, or lots of skull is retained.

{{attachment:skull_strip_dura.jpg||width="375",height="504"}}

This page will walk you through the process of fixing a subject with a skull stripping problem.  The subject below, skullstrip1_before, has a poor skull strip in which posterior regions of the cortex have been stripped away along with the skull.

{{{
freeview -v skullstrip1_before/mri/T1.mgz \
skullstrip1_before/mri/brainmask.mgz:colormap=heat:visible=false \
skullstrip1_before/mri/aseg+aparc.mgz \
-f skullstrip1_before/surf/lh.white:edgecolor=yellow \
skullstrip1_before/surf/lh.pial:edgecolor=red \
skullstrip1_before/surf/rh.white:edgecolor=yellow \
skullstrip1_before/surf/rh.pial:edgecolor=red
}}}
You can see that the segmentation and surfaces exclude some cortex in sagittal slice 101 (first image), and if you show the heat-mapped brainmask over the T1 volume (second image), you will see that these issues stem from a bad skull strip.

{{attachment:SkullStripFix_freeview.jpeg||height="350"}}

In general, there are two ways to fix a volume when there is something missing from the cortex or cerebellum - you can either clone in the missing pieces manually or adjust the parameters of mri_watershed to do it automatically.  For this case, the easiest fix is to adjust the parameters of mri_watershed.

== Adjusting watershed parameters ==
The watershed algorithm is used during the skull stripping step to find a boundary between the brain and skull. If you want the algorithm to be more conservative (i.e. if part of the brain has been removed), you will want to decrease the watershed preflooding height percentage, and if you want the algorithm to be more aggressive (i.e. part of the skull has been left behind), you will want to increase the height. You can adjust the preflooding height by passing the following flags to recon-all:

{{{
recon-all -skullstrip -wsthresh <h> -clean-bm -subjid <subject name>
}}}
where <h> is replaced with the preflooding height you'd like to use and <subject name> is replaced with your subject. The clean-bm flag is used to instruct recon-all to write over the old brainmask.mgz volume with your new edits. If you do not use this flag, your changes will not take effect.

'''Part of the brain is missing'''<<BR>> Now we will take another look at the above problem case, where part of the cortex was removed. If you suspect that certain anatomy could be an outlier, and may be responsible for making the skullstripping step fail or produce poor results, then you can try using the -no-wsgcaatlas flag (wsgcaatlas = with skull gaussian classifier array atlas). For this case, try fixing the brainmask by running the watershed command with a few different preflooding heights between 1 and 50:

{{{
recon-all -skullstrip -wsthresh <h> -clean-bm -no-wsgcaatlas -subjid skullstrip1_before
}}}
Take a look at your output volume (brainmask.mgz has been changed) along with the original T1 volume (T1.mgz).

{{{
freeview -v skullstrip1_after/mri/T1.mgz \
skullstrip1_after/mri/brainmask.mgz:colormap=heat
}}}
The accurately skull-stripped brainmask should look something like this (sagittal slice 101):

{{attachment:SkullStripFix_freeview_002.jpeg||height="350"}}

What watershed threshold value did you use to produce an optimal skull strip? Was is between 20 and 30? If so, that's because the default preflooding height is 25, which produces the cleanest skull strip for most cases. There aren't any hard and fast rules about how to select your height value, but as a general rule of thumb, if part of the brain is missing, you should start with a watershed threshold around 35, and if too much skull is remaining, you should start with a threshold of around 15.

== Using gcut ==
When the skull stripping has left a small part of dura left, it is quicker to try and rerun the skullstrip step using the -gcut flag than to do manual editing. This flag removes any extra dura that could influence the surfaces.

{{{
recon-all -skullstrip -clean-bm -gcut -subjid <subject name>
}}}
INFO: Care must be taken to thoroughly inspect your data when using -gcut. In particular, inspect the edges of gm and cerebellum for over-aggressive cutting. Open the brainmask.gcuts.mgz volume in freeview to view the voxels which gcut has removed.  We recommend viewing the brainmask.gcuts.mgz overlayed on the T1.mgz to clearly see which voxels have been removed by gcut.

{{attachment:brainmask_gcuts_sag.jpg||width="434px",height="379px"}} {{attachment:brainmask_gcuts_cor.jpg||width="434px",height="379px"}} {{attachment:brainmask_gcuts_axial.jpg||width="431px",height="378px"}}

== Regenerating surfaces after the bad skull strip is fixed ==
After the bad skull strip has been improved, you can run the following command to regenerate Freesurfer output based on the new brainmask.mgz:

{{{
recon-all -autorecon-pial -subjid <subject name>
}}}
'''Do not run this command if you are conducting the tutorial!'''
