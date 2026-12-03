#acl CmetFcdGroup:read,write,delete,revert All:
''This page is readable only by those in the CmetFcdGroup.''

See also: CmetFcdProject

= NRU Denmark FCD Collaboration =
'''Index''' <<TableOfContents>>

== Overview ==
This page describes the collaboration between the Neurobiology Research Unit in Denmark, https://nru.dk/, and MGH.  Involved are:

 * NRU:
  * [[https://nru.dk/staff/melanieganz/melanieganz.html|Melanie Ganz-Benjaminsen]]
  * [[https://nru.dk/index.php/staff-list/phd-students/170-giske-opheim|Giske Opheim]]
  * [[https://nru.dk/staff/emilholm/emilholm.html|Emil Holm]]
  * [[https://nru.dk/staff/larsp/larsp.html|Lars Pinborg]]
 * MGH:
  * Nick Schmansky
  * Bruce Fischl
  * Steve Stufflebeam
  * Allison Moreau

The project involves NRU providing MGH MRI scans from about 20+ epilepsy patients with potential FCDs for us to process with !FreeSurfer and our FCD detection software.  A Data Use Agreement was signed between Partners and NRU on 21 April 2015 (ref. Kristen Sibiga, KSIBIGA@partners.org ).  Data must be deleted upon project completion.  The goals are somewhat open-ended, but the intent is to evaluate our FCD detector in hopes of continued collaborations working with larger data-sets.

== Data Import ==
The raw data for the project is found here:

{{{
cd /cluster/p41/fcd_cmet/nrudk/rawdata
}}}
The raw data, in the form of .nii files, exists for each series of a scan session.  There are a number of subjects with multiple scan sessions, spaced months to years apart, and in these cases, the second scan is following a resection.  Only the first scan is freesurfer 'recond'.  The second scan is used to determine the location of the FCD, to match against the FS FCD detector (discussed later).

There is a 'preprocessing' step performed to select the files for freesurfer.  What's needed are the following:

 * '''T1''' - an mprage or spgr that is ~1mm iso.  if multiple images available, then pick the one with greatest gm/wm contrast and no motion artifacts.  if contrast is poor, and there are multiple images, then pick two (or three) as long as there are no artifacts.
 * '''T2 or FLAIR iso''' - a T2 or FLAIR that is ~1mm iso, for use in refining pial surfaces (as these images show dura, which T1 does not)
 * '''T2 or FLAIR sag/cor/ax''' - a thick-slice T2 or FLAIR, where one of the planes is hi-res (0.5mm) and a slice is something like 5mm.  these are not used by freesurfer in a recon, but should be included in the subject's dir for later use by a radiologist to identify an FCD using freeview.

Use mri_convert to convert the nifti to mgz and give it 'standard' name.  Here's some standard name examples:

 * 003.mgz, 009.mgz - these are two iso T1s, from series 0003 and 0009 (note the .mgz file naming, noting that T1 inputs do not need to start with 001 or be incremental, only ###.mgz).
 * T2raw.mgz or FLAIRraw.mgz - this is the name of the iso T2 or FLAIR
 * T2corraw.mgz, T2axraw.mgz, FLAIRaxraw.mgz, etc. - names of coronal or axial thick-sliced T2 or FLAIR.  these will become T2cor.mgz, etc. after a bbregister operation later.

Once these .mgz files are created, put them in the <subjid>/mri/orig directory.

== FS Recons ==
The freesurfer recon'd subjects are here:

{{{
setenv SUBJECTS_DIR /cluster/p41/fcd_cmet/nrudk/subjects
cd $SUBJECTS_DIR
source scripts/subjects.csh
}}}
The subject ID has been shortened.  These are the pre-resection scans.  T1/T2 notes indicates which T1(s) selected and if T2s exist. Processing was run with:

{{{
recon-all -s subjid -all -parallel -multistrip -gcut -FLAIRpial -nowmsa
}}}
-FLAIRpial added when FLAIRraw exists, as these noticeably improve the pial surfaces in regards to eliminating dura defects.
||'''subjID ''' ||'''scandate ''' ||'''T1/T2 notes ''' ||'''stable6 20May2015 ''' ||
||0002 ||2010-04-14_13-53 ||003 ||good ||
||0004 ||2010-09-14_12-36 ||002,005,006,T2iso ||good ||
||0010 ||2009-04-29_11-03 ||009 ||fair, 2013 scan shows rh mtl resection ||
||0011 ||2010-10-01_12-41 ||002,FLAIRiso ||good ||
||0019 ||2010-07-07_12-24 ||008,100 ||fair, poor gm contrast not corrected by 008/100 averaging ||
||0023 ||2011-02-28_09-43 || ||good (is this the same patient as 0019?) ||
||0026 ||2011-01-03_12-53 || ||good ||
||0030 ||2010-05-06_09-31 || ||good ||
||0037 ||2012-01-19_13-01 || ||good, patient is missing right temporal lobe ||
||0039 ||2010-07-20_08-57 || ||fair, needs bm edits for dura on top rh ||
||0041 ||2010-09-13_12-31 || ||good, needs lh bm edits ||
||0043 ||2011-09-12_13-04 ||002,004,FLAIRiso ||good, tiny bm edits needed, improved by flair ||
||0048 ||2011-11-24_12-54 ||no quality T1 available || ||
||0053 ||2011-05-09_12-20 ||015,FLAIRiso ||fair, needs rh control point occl, improved by flair ||
||0064 ||2010-08-30_12-52 || ||good ||
||0067 ||2012-08-24_09-39 ||004,FLAIRiso ||good, improved by flair but, needs lh bm edits ||
||0080 ||2012-07-09_12-58 ||003,FLAIRiso ||good, needs rh mtl control point, improved by flair ||
||0082 ||2007-08-31_08-44 ||no T1 || ||
||0086 ||2012-05-23_08-41 || ||fair, needs rh bm edits, poor gm contrast ||
||0092 ||2012-11-30_14-15 || ||good ||
||0109 ||2013-01-24_12-48 ||002,FLAIRiso ||good, improved by flair ||
||0110 ||2014-05-20_10-53 || ||fair ||
||0112 ||2014-03-14_13-06 ||003,FLAIRiso ||good, improved by flair, a few bm/dura edits needed, 003 has some motion artifacts ||
||0114 ||2013-04-27_13-53 || ||good, patient missing right frontal lobe ||
||0116 ||2013-01-23_15-27 || ||good, some bm edits, patient missing left parietal lobe ||
||0121 ||2012-11-19_14-49 ||002,FLAIRiso ||good, improved by flair ||
||0138 ||2008-12-29_13-18 || ||terrible quality ||
||0147 ||2009-10-09_11-56 || || ||
||0151 ||2012-11-05_15-41 || || ||
||0153 ||2010-04-12_11-48 || || ||
||0162 ||2009-05-13_12-25 || || ||
||0163 ||2010-02-23_09-21 || || ||
||0171 ||2012-08-30_13-15 || || ||
||0173 ||2012-08-24_14-31 || || ||
||0177 ||2013-01-18_11-56 || || ||
||0179 ||2009-03-04_10-19 || || ||




== FCD Post-processing ==
After recon-all processing is complete and surfaces inspected, run these commands, one at a time to generate the FCD cache data for loading into freeview.  Note that if you want to process just one subject, then edit the scripts/subjects.csh file such that your one (or more) subjects is declared for the SUBJECTS var.

{{{
cd $SUBJECTS_DIR/scripts
nohup ./register_all_left_to_right.csh >& register_all_left_to_right.log &
}}}
Prior command may take awhile.  Confirm existence of new sphere files:

{{{
cd $SUBJECTS_DIR
source scripts/subjects.csh
foreach s ($SUBJECTS)
  echo "Checking $s..."
  if ( ! -e $s/surf/lh.sphere.d1.left_right) echo "ERROR: subject $s missing lh.sphere.d1.left_right"
  if ( ! -e $s/surf/rh.sphere.d1.left_right) echo "ERROR: subject $s missing rh.sphere.d1.left_right"
end
}}}
Concurrently, this can also run:

{{{
cd $SUBJECTS_DIR/scripts
nohup ./make_variational_thicknesses.csh >& make_variational_thicknesses.log &
}}}
Confirm existence of new thickness files:

{{{
cd $SUBJECTS_DIR
source scripts/subjects.csh
foreach s ($SUBJECTS)
  echo "Checking $s..."
  if ( ! -e $s/surf/lh.thickness.var.mgz) echo "ERROR: subject $s missing lh.thickness.var.mgz"
  if ( ! -e $s/surf/rh.thickness.var.mgz) echo "ERROR: subject $s missing rh.thickness.var.mgz"
  if ( ! -e $s/surf/lh.thickness.mgz) echo "ERROR: subject $s missing lh.thickness.mgz"
  if ( ! -e $s/surf/rh.thickness.mgz) echo "ERROR: subject $s missing rh.thickness.mgz"
end
}}}
Finally, run this when the sphere and thickness files have been created for each subject:

{{{
cd $SUBJECTS_DIR
source scripts/subjects.csh
foreach s ($SUBJECTS)
  echo "========== making thickness differences for subject $s ============="
  nohup ./scripts/make_thickness_differences.csh $s >& make_thickness_differences.log &
end
}}}
== FCD Results in freeview ==
To view results for a subject:

{{{
cd /cluster/p41/fcd_cmet/nrudk/subjects
freeview -fcd $PWD subjd
}}}
If a post-resection scan is available, to create a registered version of it (to allow confirming of whether the detector found this location), put the original scan in the mri/orig directory and follow this example, run from the mri dir of the subject:

{{{
bbregister --s 0010 --mov orig/t1-003-resected-2014.mgz --reg 003resToOrig.lta --init-rr --t1 --o T1-resected-2014.mgz >& bbregister.log &
}}}
||'''subjID ''' ||'''post-resection vol ''' ||'''notes ''' ||
||0002 || || ||
||0004 || || ||
||0010 ||T1-resected-2013 ||no hit ||
||0011 || || ||
||0019 ||T1-resected-2014 ||no hit ||
||0023 ||T1-resected-2013 ||hit at lh_superiortemporal ||
||0026 || || ||
||0030 ||T1-resected-2014 ||no hit ||
||0037 ||T1-resected-2014 ||no hit ||
||0039 ||T1-resected-2014 ||hit at lh temporalpole ||
||0041 ||T1-resected-2014 ||no hit ||
||0043 ||T1-resected-2013 || ||
||0053 ||T1-resected-2013 || ||
||0064 ||T1-resected-2015 ||no hit ||
||0067 ||T1-resected-2013 ||hit at lh superiorparietal ||
||0080 ||T1-resected-2014 ||very close to rh supramarginal ||
||0086 ||T1-resected-2014 || ||
||0092 ||none available || ||
||0109 ||T1-resected-2014 ||close to lh parsorbitalis ||
||0110 ||T1-resected-2014 ||no resection found, but tumor in lh??? ||
||0112 || || ||
||0114 || || ||
||0116 || || ||
||0121 || || ||


Note: changing the thickness threshold to 1.8 and sigma to 8 usually results in about a dozen results.
