#acl BirnGroup:read,write,delete,revert All:

''This page is readable only by those in the BirnGroup.''

= Structure-Function project =

'''Index'''
<<TableOfContents>>
== Summary ==
The goal of this project is to collect a full set of structural scans in one session and then a full set of functional scans in another.  The functional tasks attempt to activate specific regions like MT, FFA, PPA, Sensorimotor, V1, etc.

== Data Collection ==
Data collection began in May of 2006 on Bay 4.  We began collecting one session per subject, of functional scans only, with the 32-channel head coil using VB-12.  This was the case for the first 3 subjects (FL_001, FL_002, FL_003), after which we added a second scan session to collect more structural scans. Originally our scans were collected as 2mm isotropic slices (FL_001, FL_002) until we decided to use 3mm iso instead.

When Bay 4 was upgraded to vb-13 we ran into problems with the 32-channel coil, scan reconstruction times were prohibitively long, and so we switched to using the 12-channel coil in September 2006.  Also in September of 2006 we began running multi-echo mprage.

In January 2007 we began scanning on Bay 3, using the 12-channel coil and vb-13.  When we moved our scan protocols over to Bay 3 Andre noticed that our functional scans on Bay 4 were not all geometrically matched so the field maps are likely useless from before.  As of May 19th, 2007 we have 3 complete subjects scanned on Bay 3 with geometrically matched functionals and field maps (FL_007, FL_008, FL_009).  At this time we also began collecting multi-echo flash data. We collected two more subjects (FL_010 and FL_011) but at this point we realized there were some problems with how the functional data was being collected [1) field map was 60 slices while DTI was 64 slices, 2) mef scans were not 1mm iso 3) the meridian mapping task was ending before scanning was finished.] In September 2006, we met with Yuka Sasaki to try to use her MT stimulus as ours was not getting us good data. Once we adapted the stimulus, we began to collect data again. Information on this data can be found on the FindingMT wiki.

=== Structural Scans ===
Our current structural protocol can be found in the Investigators-->Fischl-->Struc_vb13_12channel folder and includes:<<BR>>
1. localizer <<BR>>
2. AAScout<<BR>>
3. T2-Space<<BR>>
4. T2-Space<<BR>>
5. multi-echo mprage<<BR>>
6. DTI field map<<BR>>
7. DTI<<BR>>
8. DTI<<BR>>
9. 500um MPRAGE<<BR>>
10. 500um MPRAGE<<BR>>
11. 500um MPRAGE<<BR>>
12. multi-echo flash 30 deg flip<<BR>>
13. mulit-echo flash 20 deg flip<<BR>>
14. multi-echo flash 5 deg flip<<BR>>
15. 500um MPRAGE<<BR>>
16. 500um MPRAGE<<BR>>
17. AAScout Body Coil<<BR>>
 *''this protocol was changed on 6/1/9/07 to include 2 DTI scans and only 5 500um MPRAGEs.''

=== Functional Scans ===
Our current functional protocol is in INVESTIGATORS->Fischl->func_vb13_12channel
and includes:<<BR>>
1. localizer<<BR>>
2. AAScout<<BR>>
3. multi-echo mprage<<BR>>
4. field map<<BR>>
5. ge_func_vnback_3mm (4 runs)<<BR>>
6. ge_func_fBIRN_3mm (4 runs)<<BR>>
7. ge_func_meridian_3mm (4 runs)<<BR>>
8. ge_func_restscan_3mm (4 runs)<<BR>>

=== Functional Tasks ===
We run four basic tasks, a visual one-back, a sensorimotor task, meridian mapping, and a rest scan.Each bold directory will
have a run list file (.rlf) for each task. The runs associated with the task will be in each rlf file.<<BR>>

'''Visual One-Back'''
We borrowed this from Nancy Kanwisher.  The code is written in python and uses Vision Egg for display.  5 categories of pictures are shown, Objects, Scenes, Faces, Body Parts, and Scramble.  Some stimuli are displayed as moving and some are shown stationary.  Different comparisons of presented stimuli should show activation in MT (moving vs stationary), FFA (faces vs non-faces), PPA (scenes vs non-scenes), etc. The schedule for the moving stimuli are stored in the motion.par paradigm file. There are two stimulus types: 1. Stationary, and 2. Moving (0 is Fixation). For the one-back, the stimulus schedule is in the vnback.par paradigm file. It has 5 stimulus types.It appears that the numbering is as follows: (1) Body Parts, (2) Faces, (3) Objects, (4) Scenes, (5) Scramble (with Fixation again being 0).<<BR>>

'''Sensorimotor'''
We borrowed this from the fBIRN protocol.  It is written and displayed in ePrime.  The subject sees large checkerboard circles flash and press a response key with each flash.  This activates sensorimotor regions.On condition (On) and Fixation. <<BR>>

'''Meridian Mapping'''
We borrowed this from Nancy Kanwisher as well. It was written in DX 7.0 and was developed by Scott Slotnick.  To do the Meridian Mapping small angles of checkerboard pattern are presented in alternating horizontal and vertical directions, reaching out to the periphery.  Subjects are asked to fixate on the center dot - there is no response required.<<BR>>

'''Rest Scan'''
Subject fixates on center point.  Nothing else happens, and there is no response.<<BR>>

For directions on how to run the scans see FunctionalLocalizerScans.

== Data Location ==
The main directory is here:<<BR>>
/autofs/space/amaebi_016/users/function_structure

Dicoms are unpacked here:<<BR>>
/autofs/space/amaebi_016/users/function_structure/dicom

Recons are run here:<<BR>>
setenv SUBJECTS_DIR /space/amaebi/16/users/function_structure/recons

Functional analysis is here:<<BR>>
/autofs/space/amaebi_016/users/function_structure/funcs


== Data Processing ==
used dev environment for everything.
==== structural ====
setenv SUBJECTS_DIR /autofs/space/amaebi_016/users/function_structure/recons<<BR>>
source /usr/local/freesurfer/nmr-dev-env<<BR>>

 *For subjects with 2 scan days, recons were run on the mprage from the STRUCTURAL scan day.<<BR>>
 *For subjects with a multi-echo mprage, recons were run on the RMS average.<<BR>>
 *Some subjects were brought back to repeat a structural scan day, recons were run from those days as well (i.e., FL_003-secondday, FL_004-thirdday)<<BR>>

The following were generated as special tests:<<BR>>
FL_004-mprage1 (using a single mprage)<<BR>>
FL_004-mprage2 (using a single, but different, mprage)<<BR>>
FL_005-me_mprage1 (using a single me-mprage)<<BR>>
FL_005-me_mprage2 (using a single, but different me-mprage)<<BR>>

All other structural scans (T2-space, MEFs, and 500um mprage) have been converted, and averaged (when appropriate), registered (using fsl_rigid_register) to the recon, and linked into the subjects mri/ directory.  Parameters maps have also been created from the MEFs.<<BR>>

==== functional ====
edit the script:<<BR>>
/autofs/space/amaebi_016/users/function_structure/run-unpack<<BR>>
to have the right subject names and run to unpack Dicoms.

other processing scripts here:<<BR>>
/autofs/space/amaebi_016/users/function_structure/funcs

== Special Notes ==
001 - one scan day only. 32 channel. funcs 2mm iso<<BR>>
002 - one scan day only. 32 channel.<<BR>>
003 - one scan day only. 32 channel. funcs 3mm iso<<BR>>
004 - two scan days. Struc with 32 channel. Func with 12 channel. funcs 3mm iso <<BR>>
005 - two scan days, both 12 channel. funcs 3mm iso<<BR>>
006 - two scan days, both 12 channel. funcs 3mm iso<<BR>>
007 - two scan days, both 12 channel on bay 3. funcs 3mm iso, geom. matched<<BR>>
008 - two scan days, both 12 channel on bay 3. funcs 3mm iso, geom. matched<<BR>>
009 - two scan days, both 12 channel on bay 3. funcs 3mm iso, geom. matched<<BR>>
010 - three scan days all in bay 3, structurals with 12 channel, functionals and hires structurals (350um of MT) with 32 channel (Graham's coil). Functionals did not include the vnback task. In place of that was Yuka's MT localizer.
011 - four scan days. structurals and functionals with 12 channel in bay 3. Second set of structurals in bay 8 with 12 channel. Second set of functionals in bay 8 with 12 channel (only did MT localizer). This second set can be found as MT_001 in the FindingMT project.
