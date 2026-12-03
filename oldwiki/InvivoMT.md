#acl BirnGroup:read,write,delete,revert All:
''This page is readable only by those in the BirnGroup.''
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/MT.aspx
----
<<BR>>
<<BR>>

= In Vivo =
== Data Collection ==
Data was collected from 02/2008 until 05/2008 in Bay 8. After this date, data was collected in Bay 3. For some subjects, we used Graham's 32-channel coil and for others we used the Siemens 32-channel coil.

=== Structural scans ===
We have been collecting two varieties of ''in vivo'' high-res anatomical data for the MT project, T1-weighted 500 micron MP-RAGE data, and T2-weighted 750 micron SPACE data. (Although the SPACE data was originally intended for other areas, like the thalamus, we will also begin comparing contrast around MT.)

Protocols are under `Investigators/Jon/MT_struc_32chan_siemens`:

 1. `localizer_BC`
 1. `localizer_32_prescan_normalize`*
 1. `SNR_Map_32`
 1. `AAScout32`**
 1. `AAScoutBC`**
 1. `MEMPRAGE_4e_p2_1mm_iso`***
 1. `MPR_500um_32` (8 runs)

*: prescan normalize only forces sensitivity adjustment sequence, which produces a usable `meas.dat` file for estimating sensitivity profiles offline.

**: AAScout protocol is traditionally heavily PD weighted, so the body coil and surface coil acquisitions can also be used for sensitivity profile estimation.

***: to reduce the pain of registration, we also tend to collect standard T1-weighted MP-RAGEs for surface reconstruction.

=== Functional scans ===
Protocols are under `Investigators/Jon/MT_func_32chan_siemens`::

 1. `localizer_BC`
 1. `localizer_32`
 1. `gre_ax_top7`*
 1. `gre_ax_circle_of_10`*
 1. `gre_ax_circle_of_9`*
 1. `gre_ax_bottom_row`*
 1. `SNR_Map_32`
 1. `AAScout_32`
 1. `AAScout_BC`
 1. `MEMPRAGE_4e_p2_1mm_iso`
 1. `ge_functionals_128_slice_14s`
 1. `field_mapping_128`
 1. `ge_functionals_128_hemifield` (4 runs)
 1. `ge_functionals_128_phase_encoded` (8 runs)
 1. `ge_functionals_128_lcms` (4 runs)
 1. `ge_functionals_128_resting` (1 run)
 1. `ge_functionals_128_noise_0V` (1 run)
 1. `field_mapping_128`

*: used only with Graham's 32-channel coil.

=== Functional Tasks ===
Tasks involve subject pushing a button every time the contrast of the fixation point changes (i.e. goes from bright red to dark red):

Hemifield - block of static switching between left and right side of fixation point

Phase-encoded visuotopy - expanding and contracting rings, CW and CCW rotating wedges

LCMS - low contrast circles growing towards and away from fixation point

== Data Location ==
All data will be symlinked into this directory:

{{{
/space/rainbow/5/users/MT
}}}

Data has been moved to here as of 2018: /space/vault/8/rainbow

== Data Processing ==
<<Anchor(structuralprocessing)>>

==== structural ====
[[#structuralprocessing|structural]]

Data analysis consists of three stages: (''i'') motion correction and averaging across runs, (''ii'') registration to the cortical surface, (''iii'') laminar analysis.

For motion correction and averaging, we typically convert each series of DICOMs into `.mgz` files and average with `mri_motion_correct2`, which is a wrapper around `minctracc`. For example"

{{{
mri_motion_correct2 \
    -i mri/hires/MPR_500um_32_run01.mgz \
    -i mri/hires/MPR_500um_32_run02.mgz \
    -i mri/hires/MPR_500um_32_run03.mgz \
    -i mri/hires/MPR_500um_32_run04.mgz \
    -i mri/hires/MPR_500um_32_run05.mgz \
    -i mri/hires/MPR_500um_32_run06.mgz \
    -i mri/hires/MPR_500um_32_run07.mgz \
    -i mri/hires/MPR_500um_32_run08.mgz \
    -o mri/hires/MPR_500um_32_avg.mgz
}}}
==== functional ====
== in vivo experiment listing ==
||<style="text-align: center;">'''ID''' ||<style="text-align: center;">'''date''' ||<style="text-align: center;">'''bay''' ||<style="text-align: center;">'''coil''' ||<style="text-align: center;">'''functionals''' ||<style="text-align: center;">'''structurals''' ||<style="text-align: center;">'''recons?''' ||<style="text-align: center;">'''''notes''''' ||
||MT_002 ||2008/02/19 ||<style="text-align: center;">8 ||MGH 32 ||hemifield, visuotopy || ||Y || ||
||MT_004 ||2008/03/03 ||<style="text-align: center;">8 ||MGH 32 ||LCMS, hemifield || ||Y || ||
||MT_005 ||2008/03/10 ||<style="text-align: center;">8 ||MGH 32 ||LCMS, hemifield || ||Y ||varied contrast and scale ||
||MT_004 ||2008/03/25 ||<style="text-align: center;">8 ||MGH 32 || ||500um MPRAGE ||N ||one average, scanner trouble ||
||MT_006 ||2008/03/31 ||<style="text-align: center;">8 ||SMS 32 ||LCMS, visuotopy || ||Y || ||
||MT_007 ||2008/04/02 ||<style="text-align: center;">4 ||MGH 32 || ||500um MPRAGE ||Y || ||
||MT_007 ||2008/04/03 ||<style="text-align: center;">4 ||MGH 32 || ||750um T2 SPACE ||Y ||thalamus ||
||MT_007 ||2008/04/13 ||<style="text-align: center;">8 ||SMS 32 ||LCMS, visuotopy || ||Y || ||
||MT_004 ||2008/05/19 ||<style="text-align: center;">3 ||SMS 32 || ||750um T2 SPACE ||Y ||thalamus, V1, MT ||
||MT_009 ||2008/06/14 ||<style="text-align: center;">4 ||SMS 32 || ||750um T2 SPACE ||Y ||A1, thalamus, V1, MT ||
||MT_009 ||2008/06/14 ||<style="text-align: center;">4 ||SMS 32 || ||500um MPRAGE ||Y ||A1, thalamus, V1, MT ||
||MT_009 ||2008/06/16 ||<style="text-align: center;">3 ||SMS 32 ||LCMS, hemifield || ||Y ||tested noise scales ||
||MT_010 ||2008/06/22 ||<style="text-align: center;">3 ||SMS 32 || ||500um MPRAGE ||Y ||A1, thalamus, V1, MT ||
||MT_010 ||2008/06/22 ||<style="text-align: center;">3 ||SMS 32 || ||750um T2 SPACE ||Y ||A1, thalamus, V1, MT ||

todo: expand out functionals, recons, anatomicals, and include dates, stimuli, coil, and bay

 * MT_001 - used 12 channel because didn't fit in Graham's 32 channel; did poorly in tasks
 * MT_002 - used Graham's 32 channel for functionals; used Siemens 32 channel for structurals (also ran one T2 SPACE thalamus scan)
 * MT_003 - ''not assigned''
 * MT_004 - used Graham's 32 channel for functionals and structurals
 * MT_005 - used Graham's 32 channel for functionals; used 96 channel for structurals
 * MT_006 - used Siemens 32 channel for functionals; structurals will be done in bay 3
 * MT_007 - used Siemens 32 channel for functionals; structurals; thalamus scan
 * MT_008 - used Siemens 32 channel for functionals; structurals will be done in bay 3

== data sets acquired per subject ==
||subject ||LCMS ||hemifield ||V1 visuotopy (med-res) ||MT visuotopy (hi-res) ||T1-MPRAGE ||T2-SPACE ||
||MT_001 || ||1 ||1 || || || ||
||MT_002 || ||1 ||1 || ||1 || ||
||MT_004 ||1 ||1 || || ||1 ||1 ||
||MT_005 ||1 ||1 || || ||1 || ||
||MT_006 ||1 || ||1 || ||1 || ||
||MT_007 ||3 || ||1 ||2 ||1 ||1 ||
||MT_008 ||1 || ||1 || ||1 || ||
||MT_009 ||1 || || || ||1 ||1 ||
||MT_010 || || || || ||1 ||1 ||
||MT_011 ||1 || || || || || ||
||MT_012 || || || || || || ||
||MT_013 || || || || || || ||
||MT_014 || || || || || || ||
||MT_015 || || || || || || ||
||MT_016 || || || || || || ||
||MT_017 || || || || || || ||
||MT_018 || || || || || || ||
||MT_019 || || || || || || ||
||MT_020 || || || || || || ||
||MT_021 || || || || || || ||
||MT_022 || || || || || || ||
||MT_023 || || || || || || ||
||MT_024 || || || || || || ||
||MT_025 || || || || || || ||

Ex vivo MT data is located here [[FindingMT]] 
