#acl ExvivoGroup:read,write,delete,revert All:
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Amygdala-Labeling.aspx
----
<<BR>>
<<BR>>



= Amygdala Labeling - Protokoll =
This Wiki-Page is supposed to host the protocol for labeling amygdalar subregions.

=== Loading your volume ===
 * First, source into the freesurfer developmental environment: source /usr/local/freesurfer/nmr-dev-env
 * Open the volume you want to work on with Freeview by entering:

{{{
freeview -v volumename.mgz
}}}
 * Once freeview opens, go to file and then load your label volume.
 * When you start labeling, create a new volume and make sure the changes are made on this vol and not original.

=== Labeling: How to and Tricks ===
 * You can start labeling, using the '''Voxel Edit''' button under edit on the top bar. A drawing box will appear.
 * Make sure to choose the correct amygdalar structure colormap from the LookUp Table (it starts at 7xxx, e.g. for the Central Nucleus use 7005).
 * Start outlining the region you want to work on by using the polyline tool, with 'small clicks' make circle around nucleus of interest. Middle-click when done.
 * Use the fill tool to fill in the outlined nucleus. If needed, use freehand tool to better define nucleus.
 * Use alt+V to toggle between your label-volume and the original volume.
 * To erase, use Shift-Click (Voxel Edit Mode, Freehand). For erasing fill, use Shift-Click (Voxel Edit Mode, Fill).
 * Start with a structure you feel kind of comfortable with (e.g. lateral nucleus) and do a certain number of slices. Then start labeling all apparent nuclei in each slide.
 * If main volume looks tilted the wrong way, put cursor on bottom & rotate (to tilt to or from you) for example
 * You can get smoother (i.e. much more realistic) label-borders when you use the copy+paste function (especially with respect to the other orientations). For the next slide you only have to work on the borders or shape changes of each label:You can either copy a whole slide (i.e. all the labeled structures get copied at once) OR you can only copy one label.
  * ''Copy all labels in one slide:'' when you're in voxel edit mode, click in the window (orientation) you're working on (you can check whether the window has a blue frame, then it is active) and press ctrl+c. to paste, simply go to the next slide and click ctrl+v.
  * ''Copy just one label'': to select the label you want to copy, change into navigation mode (alt+n) and click ''in'' the label (make sure the cursor is also on that label afterwards, you can check via the red cross). Then change back to voxel edit mode (by clicking alt+e). After that, make sure that the window (orientation) you're working in is active (by checking the blue frame and clicking into the structure again. you should see the cursor as a pen).Then copy the label with ctrl+alt+c. You can paste the label to the next slide via the same command as when you paste all labels (ctrl+v). Sometimes the ''copy-one-structure'' does not seem to work, but this is mostly due to non active windows (practice it for a couple of times then it works pretty easily for you). When you think it does not work, though you did everything as described, simply try to do the copying via the options in the upper left of the freeview window for a couple of times. sometimes that helped me and I could do the copy+paste again via shortcuts. (Sounds more complicated than it is)

MAKE SURE YOU SAVE YOUR WORK AFTER ANY LITTLE CHANGE YOU MAKE TO YOUR PROJECT. You can continue working even while it's saving, as it takes a while.

=== Wishlist ===
Different colormaps and a way to 'equalize' color gradients when loading tracts, for ex.

Sticky notes (for labeling)  & ability to make landmarks w/ label colors

'Visible colors' for slice numbers (when it is white and the structure below it is white too......)

Possibility to rotate orientations individually/independently.

Toggle visibility for certain labels.

=== Cases ===
(status: January 2017)
||''Case'' ||''Judgment'' ||''labeled'' ||''PathtoFile (volume/label)'' ||''Additional Comments'' ||
||'''I21''' ||good ||Zeynep + Dorit: done, & Emma 9 slices done ||volume /autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/mef20_150um_avg_rotated_cmp08132009.mgz ||formerly noted as: mef20_150um_avg_rotated.mgz, changed by dorit 21.11. ||
|| || || ||label /autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/amygdala_zs_version6_COR_2015.mgz || ||
|| || || ||label /autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/I21_amygdala_label_dorit_012417.mgz || ||
|| || || ||label /autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/I21_9_slices_emma_012517.mgz || ||
||'''FHS38''' ||excellent ||Dorit done & Zeynep 9slices done & Emma 9 slices done ||volume /autofs/cluster/con_006/users/hires/FHS38_lh_mtl_120um/mri/flash/flash20_mtl_120um_avg.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/FHS38_lh_mtl_120um/mri/flash/FHS38_amygdala_label_dorit_012417.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/FHS38_lh_mtl_120um/mri/flash/FHS38_amygdala_zeynep_9slices_COR_2017.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/FHS38_lh_mtl_120um/mri/flash/FHS38_9_slices_emma_012517.mgz || ||
||'''FHS34''' ||good ||Dorit done & Zeynep 9slices done & Emma 9 slices done ||volume /autofs/cluster/con_004/users/hires/FHS34_lh_mtl_120um/mri/flash/flash20_mtl_120um_TR60_avg_rotated121609KH.mgz || ||
|| || || ||label /autofs/cluster/con_004/users/hires/FHS34_lh_mtl_120um/mri/flash/FHS34_amygdala_label_dorit_012417.mgz || ||
|| || || ||label /autofs/cluster/con_004/users/hires/FHS34_lh_mtl_120um/mri/flash/FHS34_amygdala_zeynep_9slices_COR_2017.mgz || ||
|| || || ||label /autofs/cluster/con_004/users/hires/FHS34_lh_mtl_120um/mri/flash/FHS3_9_slices_emma_012617.mgz  || ||
||'''FHS22''' ||good ||Zeynep done & Dorit 9slices done & Emma 9 slices done ||volume /autofs/space/rainbow_004/users/hires/FHS22_ec_amyg_7ch/mri/flash/flash20_ec_amyg_120um_avg_ras_KH.mgz || ||
|| || || ||label /autofs/space/rainbow_004/users/hires/FHS22_ec_amyg_7ch/mri/flash/amygdala_zs_ver2_082015.mgz || ||
|| || || ||label /autofs/space/rainbow_004/users/hires/FHS22_ec_amyg_7ch/mri/flash/FHS22_9_slices_dorit_012417.mgz || ||
|| || || ||label /autofs/space/rainbow_004/users/hires/FHS22_ec_amyg_7ch/mri/flash/FHS22_9_slices_emma_012517.mgz || ||
||'''I26''' ||good ||Zeynep done & Dorit 9slices done & Emma 9 slices done ||volume /autofs/cluster/con_006/users/hires/I26_mtl_small_sol_fomblin/mri/flash/flash20_mtl_100um_avg.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/I26_mtl_small_sol_fomblin/mri/flash/amygdala_zs_version2_COR_082015.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/I26_mtl_small_sol_fomblin/mri/flash/I26_9_slices_dorit_012417.mgz || ||
|| || || ||label /autofs/cluster/con_006/users/hires/I26_mtl_small_sol_fomblin/mri/flash/I26_9_slices_emma_012517.mgz  || ||
||'''I29-NEWROTATE''' ||good ||Dorit done & Zeynep 9 slices & Emma 9 slices ||volume /autofs/space/vault_006/exvivo/I29_mtl_fomblin/mri/flash/flash20_mtl_100um_avg4runs_rotX150_zs.mgz || ||
|| || || ||label /autofs/space/vault_006/exvivo/I29_mtl_fomblin/mri/flash/I29_amygdala_label_dorit_012417.mgz || ||
|| || || ||label /autofs/space/vault_006/exvivo/I29_mtl_fomblin/mri/flash/I29_zs_9slices_2017.mgz || ||
|| || || ||label /autofs/space/vault_006/exvivo/I29_mtl_fomblin/mri/flash/I29_9_slices_emma_012517.mgz || ||
||'''I27''' ||good ||Dorit done & Zeynep 9 slices & Emma 9 slices ||volume /autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/flash20_100um_avg_rotated_KH102809_ras.mgz || ||
|| || || ||label /autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/I27_amygdala_label_dorit_012417.mgz || ||
|| || || ||label /autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/amygdala_label_zeynep_9slices_2017.mgz || ||
|| || || ||label /autofs/space/rainbow_016/users/hires/I27_mtl_small_sol/mri/flash/I27_9_slices_emma_012617.mgz || ||
||'''I37''' ||good ||Emma done & Dorit 9 slices & Zeynep 9 slices ||volume /autofs/space/vault_007/users/andre_hp/I37_hp_smallsol_100um/mri/flash/mef35_100um_avg_rot_ras.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I37_hp_smallsol_100um/label/amygdala_labels/I37_amygdala_label_emma_012417.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I37_hp_smallsol_100um/label/amygdala_labels/amygdala_9slices_zs_2017.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I37_hp_smallsol_100um/mri/flash/I37_9_slices_dorit_012417.mgz || ||
||'''I40''' ||good ||Emma done & Dorit 9 slices & Zeynep 9 slices ||volume  /autofs/space/vault_007/users/andre_hp/I40_hp_smallsol_100um/mri/flash/mef35_100um_avg_rot_ras_20161104.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I40_hp_smallsol_100um/label/amygdala_labels/I40_amygdala_label_emma_012417.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I40_hp_smallsol_100um/mri/flash/I40_9_slices_dorit_012417.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I40_hp_smallsol_100um/mri/flash/I40_9_slices_zeynep_012517.mgz  || ||
||'''I42''' ||good ||Emma done & Dorit 9 slices & Zeynep 9 slices ||volume /autofs/space/vault_007/users/andre_hp/I42_hp_smallsol_100um/mri/flash/mef35_100um_avg_rot_ras_20161104.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I42_hp_smallsol_100um/label/amygdala_labels/I42_amygdala_label_emma_012417.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I42_hp_smallsol_100um/mri/flash/I42_9_slices_dorit_012417.mgz || ||
|| || || ||label /autofs/space/vault_007/users/andre_hp/I42_hp_smallsol_100um/label/amygdala_labels/I42_amygdala_label_zeynep_012517.mgz || ||




(status April 2015)
||''Case'' ||''Judgment'' ||''labeled'' ||''PathtoFile'' ||''Additional Comments'' ||
||'''I21''' ||good ||Zeynep + Dorit: done ||/autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/mef20_150um_avg_rotated_cmp08132009.mgz ||formerly noted as: mef20_150um_avg_rotated.mgz, changed by dorit 21.11. ||
|| || || ||/autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/amygdala_zs_version6_COR_2015.mgz || ||
|| || || ||/autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mri/flash/dorit_recreate_latest_label_AAA.mgz (crashed while saving: old still exists: amygdala_dk_version4_newlabel_CORTICAL_COR_2015_AAA.mgz~) || ||
||'''FHS38''' ||excellent ||Dorit done & Zeynep 3slices done ||/autofs/space/rock_004/users/hires/FHS38/FHS38_lh_mtl_120um/mri/flash/flash20_mtl_120um_avg.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/FHS38/FHS38_lh_mtl_120um/mri/flash/FHS38_amygdala_dorit_version4_COR_082015.mgz ||latnuc olfactory tract merged with CAT (old version was FHS38_amygdala_dorit_version4_COR.mgz ||
|| || || ||/autofs/space/rock_004/users/hires/FHS38/FHS38_lh_mtl_120um/mri/flash/FHS38_amygdala_zeynep_3slices_COR_2015.mgz || ||
||'''FHS34''' ||good ||Dorit done & Zeynep 3slices done ||/autofs/space/rock_004/users/hires/FHS34/FHS34_lh_mtl_120um/mri/flash/flash20_mtl_120um_TR60_avg_rotated121609KH.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/FHS34/FHS34_lh_mtl_120um/mri/flash/FHS34_dorit_version2_COR_2015_082015.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/FHS34/FHS34_lh_mtl_120um/mri/flash/FHS34_amygdala_zeynep_3slices_COR_2015.mgz || ||
||'''FHS22''' ||good ||Zeynep done & Dorit 3slices done ||/autofs/space/rock_004/users/hires/FHS22/FHS22_ec_amyg_7ch/mri/flash/flash20_ec_amyg_120um_avg_ras_KH.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/FHS22/FHS22_ec_amyg_7ch/mri/flash/amygdala_zs_ver2_082015.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/FHS22/FHS22_ec_amyg_7ch/mri/flash/dorit_3_slices_FHS22_COR_082015.mgz || ||
||'''I26''' ||good ||Zeynep done & Dorit 3slices done ||/autofs/space/rock_004/users/hires/I26/I26_mtl_small_sol_fomblin/mri/flash/flash20_mtl_100um_avg.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/I26/I26_mtl_small_sol_fomblin/mri/flash/amygdala_zs_version2_COR_082015.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/I26/I26_mtl_small_sol_fomblin/mri/flash/dorit_3slices_I26_082015.mgz || ||
||'''I26 histo''' ||? ||Zeynep thought she had done this but cannot find it || || ||
||'''I29-NEWROTATE''' ||good ||Dorit done ||/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/flash20_mtl_100um_avg4runs_rotX150_zs.mgz || ||
|| || || ||/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/I29_dk_version5_CORTICAL_COR_082015.mgz || ||
|| || || ||/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/I29_zs_3slices_2015.mgz || ||
|| || || ||- || ||
||'''I29-histo''' ||good ||Zeynep done ||/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/histo/splitVol_rotX180.mgz || ||
|| || || ||/autofs/cluster/exvivo/I29_mtl_fomblin/mri/flash/histo/amygdala_zs_new.mgz || ||
||'''I29-old dont use''' ||good ||Nicole & Dorit done ||/autofs/cluster/exvivo/I29_RT_100um/mri/flash/flash20_100um_avg_rot_cropamyg_AS_rotKH_022311.mgz || ||
|| || || ||/autofs/cluster/exvivo/I29_RT_100um/mri/flash/amygdala_122910NR.mgz || ||
|| || || ||/autofs/cluster/exvivo/I29_RT_100um/mri/flash/I29_amygdala_dorit_version4.mgz || ||
||'''FHS18''' ||fair ||- ||/autofs/space/rock_004/users/hires/FHS18/FHS18_thak/mri/flash/flash20_thal_120um_avg.mgz ||good/fair ||
||'''FHS20''' ||fair ||- ||/autofs/space/rock_004/users/hires/FHS20/FHS20_lh_ec_120um/mri/flash/flash20_ec_120um_avg.mgz ||good/fair ||
||'''FHS30''' ||poor ||- ||/autofs/space/rock_004/users/hires/FHS30/FHS30_mtl_120um/mri/flash/flash20_mtl_thal_120um_avg.mgz ||needs rotation, fair/poor ||
||'''I13''' ||poor ||- ||/autofs/space/rock_004/users/hires/I13/I13_hippocampus_250um_3_30_2005/mri/flash20_250um_avg.mgz ||bad resolution (250), needs rotation ||
||'''FHS21''' ||fair ||- ||/autofs/space/rock_004/users/hires/FHS21/FHS21_hippo_amyg/mri/flash/flash20_ec_amyg_120um_avg.mgz || ||
||'''FHS5''' ||poor ||- ||/autofs/space/rock_004/users/hires/FHS5/FHS5_rh_ec_150um_11_6_2006/mri/flash/flash20_150um_EV_avg.mgz || ||
||'''FHS8''' ||fair ||- ||/autofs/space/rock_004/users/hires/FSH8_RH/FHS8_rh_150um_0_09_2007/mri/flash/flash20_MTL_150um_long_tr_te_avg.mgz (check whether the other one might be better) ||fair/poor ||
||'''FHS19''' ||fair ||- ||/autofs/space/rock_004/users/hires/FHS19/FHS19_EC002/mri/flash/flash20_EC_120um_avg.mgz ||good/fair ||
||'''FHS37''' ||fair ||- ||/autofs/space/rock_004/users/hires/FHS37/FHS37_rh_mtl_120um/mri/flash/flash20_mtl_120um_avg.mgz ||good/fair ||
||'''I27''' ||good ||Dorit done ||/autofs/space/rock_004/users/hires/I27/I27_mtl_small_sol/mri/flash/flash20_100um_avg_rotated_KH102809_ras.mgz ||'' '' ||
|| || || ||/autofs/space/rock_004/users/hires/I27/I27_mtl_small_sol/mri/flash/amygdala_label_dorit_2015_082015.mgz || ||
|| || || ||/autofs/space/rock_004/users/hires/I27/I27_mtl_small_sol/mri/flash/amygdala_label_zeynep_2015.mgz ||3 slices done ||




(Check the Additional comments" for further distinctions in Judgments.)

=== Helpful Hints for each subregion ===
''Note: We are labeling subnuclei based primarily on Freese & Amaral's Neuronanatomy of the Primate Amygdala (Ch.1 Whalen & Phelps 2009)''

''Note: descriptions are mostly based on case I21, coronal view, and may differ a bit between cases based on rotation of the images...should be updated on a case by case basis or be put in special section for each case in the process of labeling more cases''

''Note: rather a casual description than a specific anatomical description''

==== Anterior Amygdaloid Area (AAA) ====
Other names:

 * Seen on most anterior slice
 * builds a couple with CAT in the very first slices (like two bananas) until B and L come in --> update: not necessarily
 * extends laterally until the striatal part/tracts
 * "filler" for the very anterior slices until other nuclei meet --> upodate: we're not doing this any more! (2015)

==== Cortico-amygdalaloid Transition Area ====
Other names: Periamygdaloid cortex (PAC)

 * CAT is human PAC except that it doesn't include PAC-3 which we have considered part of the cortical nucleus
 * includes Cortical nucleus since Co and CAT are hardly distinguishable --> update: we do labeled this separately now
 * CAT starts extending rather laterally/dorsal, then while going posterior it sinks/drops down more ventrally..when this happens at some point the cort sits on top of it (like a hat)

==== Paralaminar nucleus ====
Other names

 * below Basal nucleus, borders to CAT and Lateral nucleus
 * borders are very good to check on the other orientations
 * white-ish striatal sometimes mostly under BA and also a bit AB (depending on orientation)
 * borders LA when vanishing out bottom-ing BA
 * stays mostly until posterior slices and moves more medially then (under AB)

==== Hippocampal-Amygdala transition Area (HATA) ====
Other names

 * Continues to most posterior slice of amygdala
 * pops up quite posterior
 * squeezes in between CAT and Basal Nucleus
 * pushes away the "shoe of the Basal" (going more and more posterior) and "embraces" AB in a C shape more posterior
 * from C shape, becoming a thin line at the most posterior slices

NOT LABELING THIS ANYMORE --> ITS IN HIPPO LABELS

==== Accessory Basal ====
Other names

 * AB&B form a dorsally open obtuse angle which CE fits into.
 * squeezes between CAT and Basal
 * when Central Nucleus appears, CE is mostly covering the top of the AB
 * the most dorsal part of it looks like a separate nucleus (like the head of the shoe) which is surrounded roundish by the Lateral Ncl(and then

==== Basal nucleus ====
Other names Should we also label magnocellular??

 * starts being more roundish anterior (like the Lateral Ncl)
 * quickly changes oval shape (when AB comes in) into a "shoe-like" shape where the toes meet CAT

==== Lateral nucleus ====
Other names

 * start labeling that Ncl in the beginnning..it's good for orientation because is is very distinct and the contrast is quite good at the borders
 * contains big cells anterior which move lateral-dorsal when moving more posterior

==== Medial nucleus ====
Other names

 * squeezes in medially, near optical tract
 * don"t fill in the bright areas bordering optical tract
 * anterior: borders CAT but then start to cover it going more posterior
 * elongate shape
 * covers Central Ncl like a hat
 * anterior: borders CAT and Lateral Ncl posterior
 * moves in lateral direction (when going posterior) and covers CAT later too

Is supposed to continue to the most posterior end of amygdala ....but not for case I21. Is supposed to form a U-shape along the bridge between striatum & amygdala, then oval shaped

==== Central nucleus ====
Other names

 * sits on top of AB, between CAT (medially) and B (laterally)
 * borders AAA most anterior, border AB more posterior
 * is also band'-y' sometimes and not just roundish

Is supposed to extend most dorsally of all the nuclei. Has medial part which is more myelinated & lateral part that's roundish.

Bright CNR  ...

=== General Advice ===
 * make breaks while labeling!!!
 * play around with the contrast when you're not sure about a border
 * check out the other orientations for the borders..sometimes it helps (but sometimes it doesn't)
 * when correcting what you've done before....go though the slices and check the developing/course of the nucleus (at best one nucleus at a time otherwise you'll get distracted)
 * make sure you don't jump between problems (e.g. if you wanted to correct nucleus x and by doing so you suddenly discover a mistake elsewhere..note it down and go over it when you finished nucleus x..otherwise you'll get distracted)

....

=== Case-specific Guidelines: ===
...

'''Case I21:''' most anterior slice: 206 (only AAA, CAT) most posterior slice: 296 (only HATA, CAT)

Dorit"s last version: (Zeynep can you doublecheck with your last version?)

=== Start-End-Slices of Nuclei ===
||''Nuclei'' ||''Start (anterior)'' ||''End (posterior)'' ||''Additional Comments'' ||
||'''AAA''' ||206 ||233 || ||
||'''AB''' ||223 ||292 || ||
||'''ME''' ||217 ||251 || ||
||'''B''' ||216 ||289 ||changes shape at 224 ||
||'''L''' ||216 ||289 || ||
||'''PL''' ||218 ||284 ||most rostral of B,L,AB nuclei; thin sheet below B,L,AB separating them from WM ||
||'''CE''' ||231 ||293 || ||
||'''CAT''' ||206 ||296 ||defined as including cortical nucleus too (eq. to PAC) ||
||'''HATA''' ||270 ||296 || ||


''Snapshots of Start/Ending/Characteristic Slices (Dorit's version *outdated*) can be found in /autofs/space/amaebi_024/users/hires/I21_lh_mtl_150um_me2_09_22_2006/mir/flash/I21_snapshots/*'' Dorit's label: Dorit's last version (by 11th Nov): amygdala_dk_version5_env.mgz

'''Case I29:''' Location: /autofs/space/sake_021/users/hires/I29_RT_100um/mri/flash/flash20_100um_avg_rotatedKH11112009.mgz

Zeynep's label: amygdala_template_NEW_mfg.mgz

NOTE: This case is currently not to be labeled, because of its size and according processing issues. Labeleing to be continued.....

=== Start-End-Slices of Nuclei ===
||''Nuclei'' ||''Start (anterior)'' ||''End (posterior)'' ||''Additional Comments'' ||
||'''AAA''' ||384 ||369 || ||
||'''AB''' || || || ||
||'''ME''' || || || ||
||'''B''' ||368 || || ||
||'''L''' ||381 || || ||
||'''PL''' ||358 || ||most rostral of B,L,AB nuclei; thin sheet below B,L,AB separating them from WM ||
||'''CE''' ||292 ||236 || ||
||'''CAT''' ||380 || ||defined as including cortical nucleus too (eq. to PAC) ||
||'''HATA''' || || || ||


'''Case FHS34:''' Dorit is labeling this case in Berlin locally

=== Start-End-Slices of Nuclei ===
||''Nuclei'' ||''Start (anterior)'' ||''End (posterior)'' ||''Additional Comments'' ||
||'''AAA''' ||168 ||208 || ||
||'''AB''' ||196 ||281 || ||
||'''ME''' || || ||no idea, bubbles, maybe check 235 ?? ||
||'''B''' ||174 ||272 || ||
||'''L''' ||177 || ||end slices not clear because of huge bubble ||
||'''PL''' ||185 ||251 || ||
||'''CE''' ||234 ||286 || ||
||'''CAT''' ||185 ||280 ||extension to dorsal and ventral unclear ||
||'''HATA''' || || ||no idea..... ||


=== References ===
Whalen & Phelps (2009): The Human Amygdala. The Guilford Press.

Gloor, Pierre (1997): The Temporal Lobe and Limbic System. Oxford University Press.
