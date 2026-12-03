#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT ==
[[https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/Exvivo-Troubleshooting.aspx]] <<BR>>
------------------------------------------------------------------
<<BR>>
= Latest News =
2/22/12
 *Use cubic as the resampling method why rotating in freeview for a crisper image
 *Don't use the --warp flag's results from robust_register; instead use the lta with mri_convert -rt cubic to get better resampling

= Exvivo Scan Data Processing Problems =
== Error Copying Rotation with mri_vol2vol ==
If you try to copy the rotation of one volume (ie. flash20_rot.mgz) to another volume (ie. PD.mgz), for example:

{{{
mri_vol2vol --mov  PD.mgz --targ flash20_rot.mgz --o PD_rot.mgz --reg flash20_rot.mgz.lta
}}}
After running this command, if the rotation of PD_rot.mgz does not line up with flash20_rot.mgz, it may be because the original rotation was created at a time when Freeview had some rotation bugs.  To fix this, try rotating the original volume (flash20.mgz) again, then use mri_vol2vol to copy this new rotation to other volumes.

== Error Opening Volumes in Freeview ==
If you try to open a volume in Freeview, and encounter this error:

{{{
freeview flash20.mgz

znzTAGskip: tag=538968064, failed to calloc 0 bytes!
Cannot allocate memory
}}}
To fix this, copy the fix_fv.m script to the current directory:

{{{
cp /autofs/space/rock_004/users/hires/scripts/fix_fv.m .
}}}
In the current directory, open matlab and run "fix_fv".  This will fix every .mgz file in the current directory and save the fixed versions as flash20_fixed.mgz in a separate directory called fixed_mgz.

== Control Points not working well enough ==
When placing control points throughout the wm and processing it with mri_normalize to get uniform intensities across the volume, if you are finding that there are still dark patches throughout the brain and adding more control points is not helping, try adding -sigma 10 or -sigma 20 to the mri_normalize command. This will smooth the bias field (the higher the number the more it will smooth) and may fix these areas.
