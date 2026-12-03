#acl WikiUserGroup:read,write,delete,revert All:

= Cortical Hubs =

== Hypothesis ==

Biomarkers which identify areas of atrophy (thinning) provide superior AD/OC and MCI-C/MCI-NC discrimination.

=== Step 1 ===
using qdec, gather thickness maps of 401 subjects for a [[http://en.wikipedia.org/wiki/Mulligan_stew_%28food%29|Mulligan stew]] of biomarkers:

 * morphometric:
  * hippocampal vol
 * genetic:
  * E4
 * clinical:
  * MMSE score
  * CDR-SoB
 * neuropsych:
  * Trails-B
  * AVDEL_30min
  * AVDEL_6min
 * CSF:
  * abeta
  * tau
  * ptau

using data table {{{/autofs/cluster/con_002/users/ADNI/qdec/qdec.CSF401.table.dat}}} and SUBJECTS script {{{/autofs/cluster/con_002/users/ADNI/scripts/CSF401_subjs}}}

''complete:'' see {{{/autofs/cluster/con_002/users/ADNI/qdec/CorticalHubs_lh}}} and {{{/autofs/cluster/con_002/users/ADNI/qdec/CorticalHubs_rh}}}, includes .tiff and .jpeg snapshots.

=== Step 2 ===
create overlap map (abs, then mean or max-bonfcor), see {{{/autofs/cluster/con_002/users/ADNI/qdec/CorticalHubs_?h/create_overlap_map_?h}}}

''complete:'' see {{{/autofs/cluster/con_002/users/ADNI/qdec/CorticalHubs_?h/overlap_map_max-bonfcor.mgh}}}, load in either qdec or tksurfer onto fsaverage

=== Step 3 ===
establish ROIs from overlap map: draw/fill using tksurfer or qdec

''complete:'' see {{{/autofs/cluster/con_002/users/ADNI/fsaverage/label/?h.chubs*.label}}} and see {{{/autofs/cluster/con_002/users/washu/fsaverage/label/?h.oasis.chubs*.label}}}

=== Step 4 ===
map ROIs to ADNI and PPG subjects

use {{{/autofs/cluster/con_002/users/ADNI/scripts/create_chubs_label2label}}} after sourcing {{{scripts/all_subjs}}}, then create chubs.annot, chubs_gyrsulc.annot and oasis.chubs.annot files for each subject by running {{{/autofs/cluster/con_002/users/ADNI/scripts/create_chubs_annot}}},  {{{create_chubs_gyrsulc_annot}}} and {{{create_oasis_chubs_annot}}}

same steps for PPG (replace 'ppg' with 'ADNI' in the above paths).

''complete:'' see {{{subjid/label/?h.chubs.annot}}}, {{{?h.chubs_gyrsulc.annot}}} and {{{subjid/label/?h.oasis.chubs.annot}}} in every subjects dir

=== Step 5 ===
establish discrimination, prediction, and progression estimates across the 368 ADNI and 129 PPG subjs

use {{{/autofs/cluster/con_002/users/ADNI/scripts/create_chubs_stats}}} after sourcing {{{scripts/NOT-CSF401_subjs}}} (the 368 ADNI subjects not used to create the overlap map)

and/or use {{{/autofs/cluster/con_002/users/ADNI/scripts/create_oasis_chubs_stats}}} after sourcing {{{scripts/all_subjs}}}

PPG subjects found here: {{{/autofs/cluster/con_002/users/ppg}}}

use {{{/autofs/cluster/con_002/users/ppg/scripts/create_chubs_stats}}} after sourcing {{{scripts/subjects.csh}}}, then run aparcstats2table.

''complete:'' see {{{?h.*.chubs.stats}}} in {{{/autofs/cluster/con_002/users/adni/stats}}} and {{{?h.ppg.chubs.stats}}} and {{{?h.ppg.chubs_gyrsulc.stats}}} in {{{/autofs/cluster/con_002/users/ppg/stats}}}

== References ==

 * The Brain’s Default Network: Anatomy, Function, and Relevance to Disease, RANDY L. BUCKNER, JESSICA R. ANDREWS-HANNA, AND DANIEL L. SCHACTER, Ann. N.Y. Acad. Sci. 1124: 1–38 (2008). C2008 New York Academy of Sciences. doi: 10.1196/annals.1440.011.
