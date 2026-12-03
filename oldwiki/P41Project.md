#acl ExvivoGroup:read,write,delete,revert All:
This page described the P41 project. The overall aims are synergistic, but independent of each other.
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/P41-Project.aspx
----
<<BR>>
<<BR>>






<<TableOfContents>>

= Grant Aims =
'''1. Patch matching techniques for high resolution image restoration, image synthesis and cross-modal registration'''

 * Combine data of different resolution to produce high CNR, high SNR image
 * Create high CNR images from multimodal images, including clinical scans
 * Evaluate and validate by comparing synthesized and restored images to acquired one

'''2. Augment CVS registration with rsfMRI-derived correlation matrices and DWI-derived connectivity matrices for cross-subject alignment'''

 * Develop rsFRMI-based parcellation to define cortical ROIs (20 datasets for each cortical area)
 * Integrate global tractography with anatomy to give connetivity matrices
 * Integrate rsFRMI and tract solutions into CVS
 * Evaluate and validate by measuring improvement in overlap of functional regions

'''3. Segment cortical areas 25 and 32 using OCT'''

**April 2015: Bruce says lowres scan, whole hemi scan and OCT are required. Optional items are indicated with '''(optional)''' and are listed in priority order

 * Get low res scan for surfaces (most likely at 1.5T)
 * Get whole hemi scan at 7T so have BA25/32 all together
  * Still deciding on what resolution/scan parameters
  * Previously  we were scanning at 150um, but Jean could not see any anatomy in  BA25/32 or even MTL, so we are experimenting with 120um and sef to see  if it reveals more fine-scale anatomy
  * Jean thinks the cell  size and anatomy of BA 25/32 might be impossible to see in a whole hemi  scan, and our best hope is the solenoid scans
 * Get OCT
 * '''(optional)''' Get 7T solenoid scan of just BA25/32
  * Before or after flatfacing for OCT?
  * In fomblin
  * Jean  wants typical FLASH data and some other contrasts (like TSE or trufi)  for the p41 so that we have some histo/ex vivo data for area 25/32 that  we know is doable and reliable for cytoarchitecture boundaries
 * '''(optional)''' Get 15T solenoid scan of BA25/32?
  * Jean  thinks the 15T coil might be too small for the architectonic boundaries  aims, but Bruce still wants to collect data at a higher res than what  we get on the 7T to see what it looks like
  * Andre mentioned  that the uncertainty surrounding the 15T makes him think it would be  good for developing future methods, but not for getting imediately  useful data
 * '''(optional)''' Get 4.7T diffusion?
 * Manually label areas 25 and 32 in OCT and compute cross-subject maps
 * Create registration techniques for OCT and ex vivo MRI
 * Validate using Nissl stain, and compare with boundaries from OCT

'''4. Using high resolution images and improved registration from Aim 1 and 2, develop techniques for segmenting cortical areas, midbrain and brainstem nuclei'''

----
= Aim 3 Samples =
''Criteria for inclusion are samples that we have collected data on that are intended to be used or used for the p41, which would be scans or OCT investigating the boundaries of areas 25/24/32 ''

'''NOTE: '''We are currently troubleshooting the 7T whole hemi protocol. The table reflects the last dataset that was acquired on (almost) all hemis. When we settle on a protocol, this table will be updated.

== Whole Hemi Scans ==
||<tablewidth="1427px" tablestyle="text-align:center">'''Case ID''' ||'''Hemi''' ||'''7T whole hemi''' ||'''Comments''' ||'''1.5T ''' ||'''Comments''' ||'''surfaces?''' ||'''Comments''' ||
||I29 ||RH ||Y ||120um with EC coil||Y || ||Y ||was reconned using multipled versions of Bruce's scripts. Bruce is checking surfaces in I29_rh_recon using opt scripts (1/12/12) ||
||I36 ||LH ||? ||120um with EC coil ||Y || ||Y ||reorienting the brain made the volume look slightly choppy but didn't seem to affect the surfaces too much ||
||I37 ||RH ||Y ||150um scan the bad leaked. then the brain got blocked before we could rescan. Have to use the old 120um EC coil scan. ||Y || ||Y ||saw cuts caused errors on some parts of surfaces ||
||I38 ||LH ||Y ||150um ||Y || || ||maritza was doing surfs but might not have finished ||
||I39 ||RH ||Y ||150um ||Y || || ||maritza was doing surfs but might not have finished ||
||I40 ||RH ||Y ||150um (anisotropic .15x.153x.153) ||Y || || ||Allison M working on recon? ||
||I41 ||LH ||Y ||150um ||Y || ||Y ||cerebellum and brainstem attached. causing problems. Allison S is checking the surfaces ||
||I42 ||RH ||Y ||150um ||Y || || ||Lee working on recon ||


== Small solenoid scans ==
||<tablewidth="1427px" tablestyle="text-align:center">'''Case ID''' ||'''Hemi''' ||'''ROI''' ||'''7T small solenoid''' ||'''Comments''' ||'''15T''' ||'''Comments''' ||'''Misc. ''' ||
||I36 || ||subgenual A ||Y ||Collected 100um mef by running separate scans with 3 differentTEs. Also collected sef. || || || ||
||I37 ||RH ||BA25 ||Y ||Scanned with Andre's 100um Hp protocol. Jean said" "Interesting, there is clustering inferiorly (see slice 207,  or 208 in coronal view) which I thought would be higher (as in I36, I  think). But other than that, it's pretty blank." Bruce said he couldn't see any intracortical contrast, and that he  thinks it is "MR-boring." Maybe a different sample will have more  contrast? || || || ||


== OCT and Histo ==
||<tablewidth="1427px" tablestyle="text-align:center">'''Case ID''' ||'''Hemi''' ||'''ROI''' ||'''Flatfaced''' ||'''Comments''' ||'''OCT'''||'''Comments''' ||'''Sectioned''' ||'''Comments'''||'''Histo<<BR>>'''||'''Comments<<BR>>'''||
||I36||LH||subgenualA||Y||10 slices collected|| || || || || || ||
||I36||LH||subgenualB||Y||10 slices collected|| || || || || || ||




----
= Notes =
== December 9, 2015 ==
 * Scanned our first sample at 7T (I35 BA 25) using Andre's 100um Hp protoco, just to see what the data looks like. Not sure if we will move forward with this protocol  on other  samples.
 * We debated doing multiple TEs in the same scan vs  separate  scans with different TEs, but everyone agreed that multiple  TEs were  more efficient for collecting data
  * '''Note: '''   Allison S found some old info from when Andre was trying to set up  more  than 2 echoes for a solenoid scan. He can't remember why we  haven't  tried for a 4 echo scan, but said it is worth attempting since  it will  be much better than 2 echoes
 * Jean said" "Interesting, there is clustering inferiorly (see slice 207, or 208 in coronal view) which I thought would be higher (as in I36, I think). But other than that, it's pretty blank."
 * Bruce said he couldn't see any intracortical contrast, and that he thinks it is "MR-boring" ! Maybe a different sample will have more contrast?
