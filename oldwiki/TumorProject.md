#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Tumor-Project.aspx
----
<<BR>>
<<BR>>



= Tumor Project =
Page created by Allison Moreau- April 21, 2015

'''GBM Tumor project Notes'''

7/31/2014 - LV

Parent directory:

{{{
/autofs/cluster/autopsy
}}}
{{{
./docs
}}}
meeting notes, powerpoint slides, and logs.

GBM_case_log.xls – contains log of all tumor cases received, and checklist of scans, data processing steps, and tissue receive dates.

{{{
./T*
}}}
recon folders for each T (tumor)  case, sometimes containing multiple scans (diffusion, lowres). The  hires bay5 scans are typically 200um isotropic multi-echo FLASH scans (6  echoes). 1 run of 3 flip angles can be acquired in 24hrs. Echoes 3-5  tend to be too noisy or dephased to use for parameter maps. Beware that  if you decide to collect less echoes, if you change the TR then the  contrast will be different (don't change TR unless you really need to).  One 24hr MEF scan generates about 6TB of raw data (.dat files).

{{{
./tumor_cassette_2072012
}}}
several attempts were made to scan histo cassettes containing tumor tissue with the small solenoid and circle coil. Cassettes seemed to be either too small or have not enough tissue to load coil.

{{{
./T13_histo_cassettes
}}}
More histo cassettes which we flatfaced and then Caroline acquired  OCT data on for Jayashree. Not sure if the outcome was positive or not,  ask Caroline for details.

'''Contacts:'''

Elizabeth Gerstner -__ EGERSTNER@partners.org __

 * point person in Martinos Center, according to Jennie

Jayashree Kalpathy-Cramer -__ kalpathy@nmr.mgh.harvard.edu __

 * Allison M. not sure what her role is. need to find out.

Jennie Taylor - Jennie.Taylor@ucsf.edu

 * no longer at MGH, moved to UCSF, but still involved with project

Christine Lu-Emerson -__ CLU1@PARTNERS.ORG __

 * intial lead on project, left on maternity leave, not sure if still active on project

'''Notes''':

The GBM group pays for the cluster storage space.

Quota: 35000 GB

Used: 31570 GB

Raw .dat data files and individual channel recon data has been deleted to save space.

Jennie  is also collaborating with Dr. Yagi Yukako to try and align whole-brain  or blocked brain histo slices to the exvivo MRI. They have been  consulting Martin about this (historegister), but the block face  pictures they have lack any sort of orientation or coordinate  information making it near impossible to tell where each block came from  which is necessary for intialization the registration process. Getting  exvivo surfs and acquiring proper blockface images when sectioning  tissue may help.

It  would be more feasible to use exvivo surfaces and the lowres exvivo MRI  to find correspondance between highres exvivo bay5 scans and invivo  clinical scans acquired of GBM patient. Has not be proven to work though  (yet).

To  process raw streamed data acquired in Bay 5 we used to use Thomas  Witzel's offline recon scripts which Krish (former LCN software  engineer) had written a python wrapper around. Instructions can be found  here:

For  any future scans we should use Dylan's offline recon code. It works  faster, much less buggy, and it is easier to get support from Dylan if  something breaks or we need to alter something.

__https://surfer.nmr.mgh.harvard.edu/fswiki/OfflineReconDylan__

'''To Do:'''

-Try to make exvivo surfaces for T12 lowres scan.

-Apply  intensity normalization to hires scans to reduce intensity gradient  caused by neck opening on 32channel invivo coil (coils not homogeneous).

-Figure  out how to optimally combine even and odd echoes to create parameter  maps. Read-out directions alternate for even and odd echoes, causing  different b0 distortions which lead to misalignment at such high  resolution. (Applicable to other types of scans for other projects).

-Generate  SWI images using FLASH echoes (Andre and Karl Helmer). Need to use  freesurfer binary called swi_preprocess & swi_process which I  believe uses some FSL tools. More important for Brian Edlow TBI hires  scans (even though SWI scans are being acquired in bay8 also for his  project).

----
'''Allison Moreau's notes from hand-off meeting with Louis before he left:'''

Neuropathology/neurooncology research group

scanning cassettes doesn't work

T13- gave us slabs- still in Caroline's fridge. did OCT, not scans

all scans done w/ 32 ch coil in Bay 5

also in brain_demogs

started generating SWI images using meflash scans because didn't have enough time on Bay 5 to get SWI

scan protocols- saved in exvivo_data_collection/scan_protocols/bay5*on scanner, saved under Fischl

12 brains scanned so far

email from Louis to Elizabeth on 8/1/14 (his last day):

Yes, we imaged 11 cases over here on the 7T scanner (bay5).  We also got  some diffusion data for 1 case at 3T (bay6), and some lowres data for a  different case at 1.5T (bay2), which could possibly be used for generating  exvivo cortical surface models.  We had tried to acquire diffusion data  with the connectome scanner (bay8) but ran into some issues with the  diffusion sequence, which is in the process of being worked out since it  is needed for some other upcoming exvivo diffusion projects. -Louis

12/29/14- Elizabeth said in email to Allison M. about releasing unused cluster space that "we do not currently plan to scan anymore brains at this time"

----
== History ==
