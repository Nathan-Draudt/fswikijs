#acl ExvivoGroup:read,write,delete,revert All:


''This page is readable only by those in the ExvivoGroup.''

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/entorhinal-perirhinal-labels-in-fsaverage.aspx
----
<<BR>>
<<BR>>


<<TableOfContents>>

= entorhinal/perirhinal labels in fsaverage =

The subject 'fsaverage' distributed with freesurfer contains entorhinal and perirhinal cortex labels generated from exvivo data.  Below are the scripts, created by Anastasia Yendiki, used to generate those labels.  Some things of note:

 * the source data (the recon'd exvivo subjects) is here: {{{/cluster/exvivo/rock/4/users/hires/recons}}} and the subjects are defined in the script {{{/cluster/exvivo/rock/4/users/hires/recons/scripts/subjects.csh}}}
 * first run the script {{{do,average,ecpc.sh}}}, then run {{{do,annot.ecpc.sh}}}
 * the 'average' script creates these files:
{{{
fsaverage/label/?h.entorhinal.orig.mgz
fsaverage/label/?h.entorhinal.thresh.mgz
fsaverage/label/?h.perirhinal.orig.mgz
fsaverage/label/?h.perirhinal.thresh.mgz
}}}
 * the 'annot' script creates these files:
{{{
fsaverage/label/?h.entorhinal.label
fsaverage/label/?h.entorhinal.thresh.label
fsaverage/label/?h.perirhinal.label
fsaverage/label/?h.perirhinal.thresh.label
}}}
 * '''note:''' the four .label files need to be copied to the {{{fsaverage/label}}} directory of the distributed fsaverage subject found in CVS. but note that the 'annot' script does not have _exvivo in their name, so the four files should be copied to that name, example:
{{{
foreach h (lh rh)
foreach l (entorhinal perirhinal)
cp $h.$l.label /path/to/distributed/fsaverage/label/$h.${l}_exvivo.label
cp $h.$l.thresh.label /path/to/distributed/fsaverage/label/$h.${l}_exvivo.thresh.label
end
end
}}}

See also:
 * [[BrodmannAreaMaps]]
 * [[Entorhinal]]
 * [[Perirhinal]]

== do,average,ecpc.sh ==
{{{
#! /bin/tcsh -f
#
# Average individual post mortem labels of the entorhinal and perirhinal cortex
#

source /cluster/exvivo/rock/4/users/hires/recons/scripts/subjects.csh

set labelist = (perirhinal entorhinal)

set hemilist = (lh rh)

set reglist = (surf)

set surflist = sphere.reg

set onpbs = 0
set hname = `hostname -s`
if ($hname == tensor || $hname == launchpad) then
  set onpbs = 1
else
  set tmpdir = /tmp/average,pm.$$
  mkdir -p $tmpdir
endif

if ($#argv > 0) then
  set labelist = $argv[1]
endif
if ($#argv > 1) then
  set hemilist = $argv[2]
endif

foreach hemi ($hemilist)
  foreach label ($labelist)
    if ($onpbs) then		# Parallelize by label and hemisphere
      pbsubmit -e ayendiki -q p30 -c "$0 $label $hemi"
    else
      if ($label == entorhinal) then
        set labin = lowres_area28_surf_newv2.open

        if ($hemi == lh)	set subjlist = ($EC_LH_SUBJECTS)
        if ($hemi == rh)	set subjlist = ($EC_RH_SUBJECTS)
      else if ($label == perirhinal) then
        set labin = lowres_PC_surf

        if ($hemi == lh)	set subjlist = ($PC_LH_SUBJECTS)
        if ($hemi == rh)	set subjlist = ($PC_RH_SUBJECTS)
      endif

      #
      # Get label histogram using surface or volume registration
      #
      foreach regtype ($reglist)
        if ($regtype == surf) then		# Surface registration
          set labout = $label
        else if ($regtype == vol) then		# Volume registration
          set labout = $label.vol
        endif

        set nvoxavg = 0

        foreach subj ($subjlist)
          #
          # Map individual labels to fsaverage
          #
          if ($regtype == surf) then		# Surface registration
            set cmd = mri_label2label
            set cmd = ($cmd --srclabel \
                            $SUBJECTS_DIR/$subj/label/$hemi.$labin.label)
            set cmd = ($cmd --srcsubject $subj)
            set cmd = ($cmd --trglabel $tmpdir/$hemi.$labout.$subj.label)
            set cmd = ($cmd --trgsubject fsaverage)
            set cmd = ($cmd --regmethod surface --hemi $hemi)
            set cmd = ($cmd --outmask $tmpdir/$hemi.$labout.$subj.mgz)
            echo $cmd
            $cmd
          else if ($regtype == vol) then	# Volume registration
            set cmd = mri_label2label
            set cmd = ($cmd --srclabel \
                            $SUBJECTS_DIR/$subj/label/$hemi.$labin.label)
            set cmd = ($cmd --srcsubject $subj)
            set cmd = ($cmd --trglabel $tmpdir/$hemi.$labout.$subj.label)
            set cmd = ($cmd --trgsubject fsaverage)
            set cmd = ($cmd --regmethod volume)
            echo $cmd
            $cmd

            set cmd = mri_label2vol
            set cmd = ($cmd --label $tmpdir/$hemi.$labout.$subj.label)
            set cmd = ($cmd --temp  $SUBJECTS_DIR/fsaverage/mri/brain.mgz)
            set cmd = ($cmd --identity)
            set cmd = ($cmd --o     $tmpdir/$hemi.$labout.$subj.mgz)
            echo $cmd
            $cmd
          endif

          #
          # Calculate average size of individual labels
          #
          set cmd = mri_segstats
          set cmd = ($cmd --seg $tmpdir/$hemi.$labout.$subj.mgz)
          set cmd = ($cmd --sum $tmpdir/$hemi.$labout.$subj.txt)
          echo $cmd
          $cmd

          set nvox = `grep -v "^#" $tmpdir/$hemi.$labout.$subj.txt \
                      | awk '{if ($2 > 0) print $3}'`
          set nvoxavg = `echo "$nvoxavg + $nvox" | bc`
        end

        set nvoxavg = `echo "$nvoxavg / $#subjlist" | bc -l`

        #
        # Save original (unthresholded) histogram
        #
        set cmd = mri_concat
        set cmd = ($cmd --i `printf "$tmpdir/$hemi.$labout.%s.mgz " $subjlist`)
        set cmd = ($cmd --sum)
        set cmd = ($cmd --o $SUBJECTS_DIR/fsaverage/label/$hemi.$labout.orig.mgz)
        echo $cmd
        $cmd

        #
        # Find the # of subjects at which to threshold the label histogram
        # to get an average label of size approx. equal to the average size
        # of the individual labels
        #
        set cmd = mri_segstats
        set cmd = ($cmd --seg $SUBJECTS_DIR/fsaverage/label/$hemi.$labout.orig.mgz)
        set cmd = ($cmd --sum $tmpdir/$hemi.$labout.txt)
        echo $cmd
        $cmd

        grep -v "^#" $tmpdir/$hemi.$labout.txt \
        | awk '{if ($2 > 0) print $2, $3}' \
        | sort --numeric --reverse \
        > $tmpdir/$hemi.$labout.nsubj,nvox.txt

        echo nsubj nvox
        cat $tmpdir/$hemi.$labout.nsubj,nvox.txt

        cat $tmpdir/$hemi.$labout.nsubj,nvox.txt \
        | awk -v navg=$nvoxavg -v ntot=0 \
          '{ntot+=$2; print (navg<ntot)?(ntot-navg):(navg-ntot), $1}' \
        | sort --numeric \
        > $tmpdir/$hemi.$labout.diffvox,nsubj.txt

        set nthresh = `head -1 $tmpdir/$hemi.$labout.diffvox,nsubj.txt \
                       | awk '{print $2}'`

        #
        # Threshold label histogram at the computed # of subjects
        #
        set cmd = mri_mask
        set cmd = ($cmd -T `echo "$nthresh-1" | bc`)	# Mask out < $nthresh
        set cmd = ($cmd $SUBJECTS_DIR/fsaverage/label/$hemi.$labout.orig.mgz)
        set cmd = ($cmd $SUBJECTS_DIR/fsaverage/label/$hemi.$labout.orig.mgz)
        set cmd = ($cmd $SUBJECTS_DIR/fsaverage/label/$hemi.$labout.thresh.mgz)
        echo $cmd
        $cmd
      end
    endif
  end
end
}}}

== do,annot,ecpc.sh ==
{{{
#! /bin/tcsh -f
#
# Convert histograms of post-mortem labels to an annotation
#

setenv SUBJECTS_DIR /space/rock/4/users/hires/recons

set labelist = ( entorhinal )
set bannot = ec
set labelist = ( perirhinal )
set bannot = pc

set avgdir = $SUBJECTS_DIR/fsaverage
set balut = /space/aspasia/1/users/ayendiki/ba/colortable_BAop.txt

set usethresh = 1			# Use thresholded or original averages?
set regtype = surf			# Use surface or volume registration?

if ($usethresh) then
  set suffix = thresh
else
  set suffix = orig
endif

if ($regtype == vol) then
  set suffix = vol.$suffix
endif


set tmpdir = /tmp/annot,bas.$$
mkdir -p $tmpdir

foreach hemi (lh rh)
  #
  # Find which label has the maximum subject count at each node
  #
  set cmd = mri_concat
  set cmd = ($cmd --i `printf "$avgdir/label/$hemi.%s.$suffix.mgz " $labelist`)
  set cmd = ($cmd --max-index-prune)
  set cmd = ($cmd --o $avgdir/label/$hemi.$bannot.$suffix.mgz)
  echo $cmd
  $cmd

  #
  # Repeat until each label has only one cluster
  #
  set redo = 1

  while ($redo)
    #
    # Clean up original labels by removing any secondary clusters
    #
    set redo = 0

    @ k = 1
    while ($k <= $#labelist)
      set cmd = mri_binarize
      set cmd = ($cmd --i $avgdir/label/$hemi.$bannot.$suffix.mgz)
      set cmd = ($cmd --match $k)
      set cmd = ($cmd --o $tmpdir/$hemi.$labelist[$k].$suffix.mgz)
      echo $cmd
      $cmd

      if ($regtype == surf) then		# Surface-based registration
        set cmd = mri_surfcluster
        set cmd = ($cmd --subject fsaverage)
        set cmd = ($cmd --hemi $hemi)
        set cmd = ($cmd --surf white)
      else if ($regtype == vol) then		# Volume-based registration
        set cmd = mri_volcluster
        set cmd = ($cmd --fsaverage)
      endif
      set cmd = ($cmd --in $tmpdir/$hemi.$labelist[$k].$suffix.mgz)
      set cmd = ($cmd --thmin 0.5)
      set cmd = ($cmd --ocn $tmpdir/$hemi.$labelist[$k].clus.$suffix.mgz)
      set cmd = ($cmd --sum $tmpdir/$hemi.$labelist[$k].clus.$suffix.txt)
      echo $cmd
      $cmd

      set ncluster = `tail -n 1 $tmpdir/$hemi.$labelist[$k].clus.$suffix.txt \
                      | awk '{print $1}'`

      if ($ncluster > 1) then
        set redo = 1

        set cmd = mri_binarize
        set cmd = ($cmd --i $tmpdir/$hemi.$labelist[$k].clus.$suffix.mgz)
        set cmd = ($cmd --max 1)
        set cmd = ($cmd --o $tmpdir/$hemi.$labelist[$k].clus.$suffix.mgz)
        echo $cmd
        $cmd

        set cmd = mri_mask
        set cmd = ($cmd $tmpdir/$hemi.$labelist[$k].$suffix.mgz)
        set cmd = ($cmd $tmpdir/$hemi.$labelist[$k].clus.$suffix.mgz)
        set cmd = ($cmd $tmpdir/$hemi.$labelist[$k].$suffix.mgz)
        echo $cmd
        $cmd
      endif

      @ k = $k + 1
    end

    if ($redo) then
      #
      # Find which label has the maximum subject count at each node
      #
      set cmd = mri_concat
      set cmd = ($cmd --i `printf "$tmpdir/$hemi.%s.$suffix.mgz " $labelist`)
      set cmd = ($cmd --max-index-prune)
      set cmd = ($cmd --o $avgdir/label/$hemi.$bannot.$suffix.mgz)
      echo $cmd
      $cmd
    endif
  end

  if ($regtype == surf) then		# Surface-based averages
    #
    # Convert to label format
    #
    @ k = 1
    while ($k <= $#labelist)
      set cmd = mri_cor2label
      set cmd = ($cmd --i $avgdir/label/$hemi.$bannot.$suffix.mgz)
      set cmd = ($cmd --id $k)
      set cmd = ($cmd --l $hemi.$labelist[$k].$suffix.label)
      set cmd = ($cmd --surf fsaverage $hemi white)
      echo $cmd
      $cmd

      @ k = $k + 1
    end

    #
    # Merge labels into an annotation
    #
    rm -f $avgdir/label/$hemi.$bannot.$suffix.annot

    set cmd = mris_label2annot
    set cmd = ($cmd --s fsaverage)
    set cmd = ($cmd --hemi $hemi)
    set cmd = ($cmd --ctab $balut)
    set cmd = ($cmd `printf "--l $avgdir/label/$hemi.%s.$suffix.label " $labelist`)
    set cmd = ($cmd --a $bannot.$suffix)
    set cmd = ($cmd --noverbose)
    echo $cmd
    $cmd
  endif
end
}}}
