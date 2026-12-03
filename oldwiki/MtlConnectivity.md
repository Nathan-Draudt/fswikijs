#acl BirnGroup:read,write,delete,revert All:

''This page is readable only by those in the BirnGroup.''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/MTL-Connectivity.aspx
----
<<BR>>
<<BR>>

= MTL Functional Connectivity Study =

'''Index'''
<<TableOfContents>>

== Summary ==
The goal of this project is to collect high resolution anatomical data and task-based functional data to outline areas we can later predict using a combination of resting state and and diffusion data.  We hope to do connectivity-based segmentation of MT, amygdala, and maybe thalamus. Resting state data will be used for inter-subject registration to see if the ROIs align.

== Recruiting ==

Copies of advertisements and fliers are located under attachments in INSIGHT.  Additionally these documents can be found:
{{{
/autofs/cluster/tract/struct_func_connectivity/new_flyer.doc
/autofs/cluster/tract/struct_func_connectivity/advertisement.doc
}}}

== Data Collection ==
Data collection began in May 2011. Data is collected on the 3T in bay 4 using the 32 channel coil. The software is VB17A. We would like to collect 30 subjects over 2 years starting with a goal of 10 to see if this method works.

== Data Location ==
Data is located here:
{{{
/autofs/cluster/tract/struct_func_connectivity
}}}

  Subject IDs take the following format: mtl_fcMRI_???. All data should be deidentified, defaced, and have permissions limited to group '''birn'''.<<BR>><<BR>>

A list of potential subjects is kept here:
{{{
/autofs/cluster/tract/struct_func_connectivity/mtl_fcMRI_subjects.xls
}}}

  Access to this list of subjects is restricted to the '''birn''' group.

  Along with subject contact information, this spreadsheet contains scan dates, which consent form was used, date subject payment form was turned in, and demographic data needed for IRB and grant enrollment reports.  

<<BR>>
A summary of data collected on each subject and who analyzed it is here:
{{{
/autofs/cluster/tract/struct_func_connectivity/mtl_fcMRI_analysis.xls
}}}

<<BR>>
Template emails for recruiting subjects and giving instructions on coming to the Martinos Center to be scanned are here:
{{{
/autofs/cluster/tract/struct_func_connectivity/emails
}}}

<<BR>>
An electronic copy of the consent form, documentation of consent, IRB-approved metal screening form, and IRB approved recruitment ads are located here:
{{{
/autofs/cluster/tract/struct_func_connectivity/consent_forms
}}}

 '''Paper copies with certain fields pre-filled are located on the shelf next to the desk to the right of Maritza's desk.'''

<<BR>>
Instructions on what to do during the scan, including a checklist of what to tell the subject, instructions on how to run the scans, and instructions on running the fMRI tasks are located here:
{{{
/autofs/cluster/tract/struct_func_connectivity/instructions
}}}

=== Scan times ===
'''''Consider distributing some of the functional tasks into a separate anatomical session so subjects don't get so fatigued with the tasks.'''''

FUNCTIONAL SESSION
<<BR>>''20-30 minutes for set up has been the average; 5 minutes to clean up room at end of scan, 10 minutes to cleanup console room (can be simultaneous with scan room clean up)''
<<BR>> ''Keep in mind that in addition to set up time we should also take into account time spent talking to subject in between scans, setting up stimulus, reshimming for whole head field maps''
<<BR>> ''The above seems to take 30 minutes extra scan time''
||localizer   ||                    00:09|| ||
||AAscout  ||                       00:46|| ||
||SNR_Map_32    ||                  00:58|| ||
||moco_nav_set   ||                 00:00|| ||
||MEMPRAGE_moco_4e_p2_1mm_iso   ||  06:36|| +2:20 to reconstruct = '''08:56'''||
||DistCorMap (for MT&Visuotopy) ||  00:20|| x8 runs = 18:24; Subtotal for section = '''18:44'''||
||visuotopy_DistCor_27slc_2mm ||    02:18|| ||
||MT_LCMS_DistCor_27slc_2mm ||      02:18|| x2 runs = '''04:36'''||
||DistCorMap_rest_66slc ||          00:48|| x2 runs = 11"42; Subtotal for section = '''14:33'''||
||rest_DistCor_66slc_2mm ||         05:51|| ||
||fieldmapping_2D_66+4slc ||         02:03|| ||
||DistCorMap_vnback_33slc ||        00:11|| x3 runs = 10:12; Subtotal for section = '''10:23'''||
||vnback_DistCor_33slc_3mm ||       03:24|| ||
||DistCorMap_Diffusion ||           00:49|| Subtotal for section = '''10:36'''||
||Diffusion_DistCor ||              09:47|| ||
||                  ||                   ||'''Total = 1:09:41'''|| 

'''Notes''':<<BR>>
 30 mins of retinotopy (visuotopy) is very good but 20 mins (8 runs) is good enough. FEF was 5:24 long.
<<BR>><<BR>>


=== Current Functional Tasks (as of 10/24/2012) ===
 1. vnback --> activates FFA (fusiform face area), PPA (parahippocampal place area), EBA, LOC
 1. LCMS --> MT 
 1. V1 and V2? 

We run three basic tasks: a visual one-back, LCMS stimulus, and a rest scan.

'''Visual One-Back'''<<BR>>
We borrowed this from Nancy Kanwisher.  The code is written in python and uses Vision Egg for display.  5 categories of pictures are shown, Objects, Scenes, Faces, Body Parts, and Scramble.  Some stimuli are displayed as moving and some are shown stationary.  Different comparisons of presented stimuli should show activation in MT (moving vs stationary), FFA (faces vs non-faces), PPA (scenes vs non-scenes), etc. The schedule for the moving stimuli are stored in the motion.par paradigm file. There are two stimulus types: 1. Stationary, and 2. Moving (0 is Fixation). For the one-back, the stimulus schedule is in the vnback.par paradigm file. It has 5 stimulus types.It appears that the numbering is as follows: (1) Body Parts, (2) Faces, (3) Objects, (4) Scenes, (5) Scramble (with Fixation again being 0).<<BR>>

*These tasks are explained more thoroughly in the instructions 

=== Run in the past ===

Additional functional task: FEF task - activates frontal eye fields 

'''''We no longer run a separate session for the below and won't until we can determine how to get good high res data of the amygdala.'''''
<<BR>>ANATOMICAL SESSION
<<BR>>''Include 10 minutes of talking to subject and waiting for meflash to reconstruct; 20-30 minutes for set up; 15 minutes for breakdown''
<<BR>> ''Keep in mind that "set up" should also take into account time spent talking to subject in between scans and shimming''
||localizer  ||                     '''00:09'''|| ||
||AAscout  ||                       '''00:46'''|| ||
||moco_nav_set     ||              ''' 00:00'''|| ||
||MEMPRAGE_moco_4e_p2_1mm_iso   || ''' 06:36''' || 2:30 to reconstruct ||
||MEFLASH_8e_1mm_iso_05deg ||        '''04:03''' || takes some time to reconstruct, can't start until done||
||MPRAGE_moco_p2_550um_iso ||       '''10:39''' || 3mins to reconstruct||
||MEFLASH_8e_1mm_iso_30deg ||       ''' 04:03''' || takes some time to reconstruct, can't start until done||
||MPRAGE_moco_p2_550um_iso ||       '''10:39''' || 3 mins to reconstruct||
||DIFFUSION_DistCorMap  ||         '''01:40'''||  includes reconstruction time  ||
||DIFFUSION_DistCor  ||             '''09:47'''  || ||
||MPRAGE_moco_p2_550um_iso ||       '''10:39''' || ||
|| || || '''Total Time = 59:01'''||

If time:
||PD_TSE_coronal     ||             '''03:26'''  || ||
|| || ||'''Total time with this = 1:02:27'''||
||MPRAGE_moco_p2_550um_iso  ||      '''10:39''' || 3 mins to reconstruct ||
|| || ||'''Total Time with this = 1:13:06'''||
||MEFLASH_8e_1mm_iso_20deg ||       ''' 04:03''' || takes some time to reconstruct, can't start until done||
|| || ||'''Total Time with this = 1:17:09'''||

== Analysis ==
=== MEMPRAGE ===

=== meflash ===

Create the following directories and convert meflash dicoms:

{{{
cd /location/of/subject
mkdir -p mri/meflash
}}}

Create averages of each flip:

{{{
cp /autofs/cluster/tract/struct_func_connectivity/scripts/avg_runs.csh /location/of/subject/mri/meflash
}}}

After creating averages of each flip, move averages into folder named ''avg'', this is because when we create the parameter maps we only want to feed mri_ms_fitparms the individual echoes:

{{{
mkdir avg
}}}

Now create the parameter maps in the subjects' mri/meflash dir in '''launchpad''':

{{{
cd /location/of/subject/mri
mkdir parameter_maps_meflash
cd meflash
pbsubmit -c "mri_ms_fitparms mef*_echo*.mgz ../parameter_maps_meflash
}}}


=== 550um MPRAGE ===
 
Create the following directories and convert mprage dicoms 

{{{
cd /location/of/subject/mri
mkdir mprage
}}}

'''Registering meflash to MPRAGE'''

Use robust_register to register each mprage run to run1, this will create a folder named ''reg_runs_robust'':

{{{
cp /autofs/cluster/tract/struct_func_connectivity/scripts/register_flash_runs_hires.csh /location/of/subject/mri/mprage
}}}

Put a copy of MPRAGE_moco_p2_550um_iso_run1.mgz into the ''reg_runs_robust'' dir:

{{{
cp /location/of/subject/mri/mprage/MPRAGE_moco_p2_550um_iso_run1.mgz /location/of/subject/mri/mprage/reg_runs_robust/
}}}

Now rename MPRAGE_moco_p2_550um_iso_run1.mgz:

{{{
mv MPRAGE_moco_p2_550um_iso_run1.mgz MPRAGE_moco_p2_550um_iso_run1_reg.mgz
}}}

Create an average of the four MPRAGE_moco_p2_550um_iso_run*_reg.mgz runs in the ''reg_runs_robust'' dir in '''launchpad''':

{{{
cp /autofs/cluster/tract/struct_func_connectivity/scripts/avg_reg_runs.csh /location/of/subject/mri/mprage/reg_runs_robust
}}}
 
Use a flash scan from the ''parameter_maps_meflash'' dir to register to the average of the mprage runs, use the following script to register the meflash to the mprage, edit the script for the particular runs that you choose:

{{{
cp autofs/cluster/tract/struct_func_connectivity/scripts/register_flash_runs_hires.csh /location/of/subjects/mri/mprage/reg_runs_robust
}}}

=== vnback analysis ===
The paradigm files part is a
little tricky since each run needs a different paradigm file.

vnback instructions
/autofs/cluster/tract/struct_func_connectivity/fMRI/vnback_notes

vnback logs for each subject:
/autofs/cluster/tract/struct_func_connectivity/vnback_logs

I copied the paradigm files from one subject here.  I just need to figure
out which run each one corresponds to.
/autofs/cluster/tract/struct_func_connectivity/vnback_logs/paradigm_files
