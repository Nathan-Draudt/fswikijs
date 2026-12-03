#acl SalatGroup:read,write,delete,revert All:

= David's Spreadsheets =
A series of scripts were used to extract values from the WMPARC stats file to generate a tabular spreadsheet of the output.  asegstats2table does not work on this, yet.<<BR>>
<<TableOfContents>>

== Script Location ==
most of the scripts are here:
{{{
~jpacheco/analysis_scripts
}}}
there are been various iterations, all very similar:
{{{
wmparc_stats_single.csh
wmparc_stats_asegvals.csh
wmparc_stats_ctxvals.csh
wmparc_stats_ctxvals2.csh
wmparc_stats_wmvals.csh
wmparc_stats_wmvals2.csh
wmparc_stats.csh
}}}

||wmparc_stats_single.csh||runs the wmparc_stats script on a single subject with usage {{{wmparc_stats_single.csh <subjid>}}}||
||wmparc_stats_asegvals.csh||only gets the aseg structures out of the wmparc stats file||
||wmparc_stats_ctxvals.csh||only runs on the ctx-* labels from the wmparc stats file, and only on the first half of them||
||wmparc_stats_ctxvals2.csh||only runs on the ctx-* labels from the wmparc stats file, and only on the second half of them||
||wmparc_stats_wmvals.csh||only runs on the wm-* labels from the wmparc stats file, and only on the first half of them||
||wmparc_stats_wmvals2.csh||only runs on the wm-* labels from the wmparc stats file, and only on the second half of them||
||wmparc_stats.csh||runs on all ctx-* and wm-* labels and all aseg labels||

* this last script creates a spreadsheet that is too large for excel to handle, which is why it was broken up into smaller scripts.  All of the above scripts were all written in 2006 to work on the large (700) Buckner set, and are coded to get demographics on that data.

There was one script that was written in June 2007 to work on the OASIS test-retest data, this is coded to get demographics on this set, and also only reports on the hippocampus volumes, and all the wm and ctx volumes.  It is located:
{{{
/autofs/space/sake_019/users/test-retest/scripts/wmparc_stats.csh
}}}

== Parts of the script ==
While each script is different there are basic parts that are all the same.  The beginning of the script sets up variables, the middle of the script greps various files, and the end echoes everything into a log file.  For example, I'll walk you through the latest script, wmparc-stats.csh (built for OASIS data, reports on only the hippo volume, and all wm and ctx volumes.)

'''Beginning - setting up variables'''<<BR>>
The beginning of the script {{{/autofs/space/sake_019/users/test-retest/scripts/wmparc_stats.csh}}} looks like this:
{{{
#!/bin/tcsh -f
set echo = 1

source $SUBJECTS_DIR/scripts/subjects.csh

##***********ENTER YOUR VARIABLES***********##
##set up your subjects here - use variable from subjects,csh or list IDs
set subjs = ($tp1 $tp2)


##set up your measures-of-interest here, must be as appears in aseg.stats
#set meas = (ICV)

##set up your subcortical volumes of interest here, must be as appears in aseg.stats
set vols = (Left-Hippocampus               \
Right-Hippocampus)

set ctxvols = ( ctx-lh-bankssts                \
 ctx-lh-caudalanteriorcingulate \
 ctx-lh-caudalmiddlefrontal     \
 ctx-lh-corpuscallosum          \
 ctx-lh-cuneus                  \
 ctx-lh-entorhinal              \
 ctx-lh-fusiform                \
 ctx-lh-inferiorparietal        \
 ctx-lh-inferiortemporal        \
 ctx-lh-isthmuscingulate        \
 ctx-lh-lateraloccipital        \
 ctx-lh-lateralorbitofrontal    \
 ctx-lh-lingual                 \
 ctx-lh-medialorbitofrontal     \
 ctx-lh-middletemporal          \
 ctx-lh-parahippocampal         \
 ctx-lh-paracentral             \
 ctx-lh-parsopercularis         \
 ctx-lh-parsorbitalis           \
 ctx-lh-parstriangularis        \
 ctx-lh-pericalcarine           \
 ctx-lh-postcentral             \
 ctx-lh-posteriorcingulate      \
 ctx-lh-precentral              \
 ctx-lh-precuneus               \
 ctx-lh-rostralanteriorcingulate\
 ctx-lh-rostralmiddlefrontal    \
 ctx-lh-superiorfrontal         \
 ctx-lh-superiorparietal        \
 ctx-lh-superiortemporal        \
 ctx-lh-supramarginal           \
 ctx-lh-frontalpole             \
 ctx-lh-temporalpole            \
 ctx-lh-transversetemporal      \
 ctx-rh-bankssts                \
 ctx-rh-caudalanteriorcingulate \
 ctx-rh-caudalmiddlefrontal     \
 ctx-rh-corpuscallosum          \
 ctx-rh-cuneus                  \
 ctx-rh-entorhinal              \
 ctx-rh-fusiform                \
 ctx-rh-inferiorparietal        \
 ctx-rh-inferiortemporal        \
 ctx-rh-isthmuscingulate        \
 ctx-rh-lateraloccipital        \
 ctx-rh-lateralorbitofrontal    \
 ctx-rh-lingual                 \
 ctx-rh-medialorbitofrontal     \
 ctx-rh-middletemporal          \
 ctx-rh-parahippocampal         \
 ctx-rh-paracentral             \
 ctx-rh-parsopercularis         \
 ctx-rh-parsorbitalis           \
 ctx-rh-parstriangularis        \
 ctx-rh-pericalcarine           \
 ctx-rh-postcentral             \
 ctx-rh-posteriorcingulate      \
 ctx-rh-precentral              \
 ctx-rh-precuneus               \
 ctx-rh-rostralanteriorcingulate\
 ctx-rh-rostralmiddlefrontal    \
 ctx-rh-superiorfrontal         \
 ctx-rh-superiorparietal        \
 ctx-rh-superiortemporal        \
 ctx-rh-supramarginal           \
 ctx-rh-frontalpole             \
 ctx-rh-temporalpole            \
 ctx-rh-transversetemporal      )

set wmvols = (  wm-lh-bankssts                 \
 wm-lh-caudalanteriorcingulate  \
 wm-lh-caudalmiddlefrontal      \
 wm-lh-corpuscallosum           \
 wm-lh-cuneus                   \
 wm-lh-entorhinal               \
 wm-lh-fusiform                 \
 wm-lh-inferiorparietal         \
 wm-lh-inferiortemporal         \
 wm-lh-isthmuscingulate         \
 wm-lh-lateraloccipital         \
 wm-lh-lateralorbitofrontal     \
 wm-lh-lingual                  \
 wm-lh-medialorbitofrontal      \
 wm-lh-middletemporal           \
 wm-lh-parahippocampal          \
 wm-lh-paracentral              \
 wm-lh-parsopercularis          \
 wm-lh-parsorbitalis            \
 wm-lh-parstriangularis         \
 wm-lh-pericalcarine            \
 wm-lh-postcentral              \
 wm-lh-posteriorcingulate       \
 wm-lh-precentral               \
 wm-lh-precuneus                \
 wm-lh-rostralanteriorcingulate \
 wm-lh-rostralmiddlefrontal     \
 wm-lh-superiorfrontal          \
 wm-lh-superiorparietal         \
 wm-lh-superiortemporal         \
 wm-lh-supramarginal            \
 wm-lh-frontalpole              \
 wm-lh-temporalpole             \
 wm-lh-transversetemporal       \
 Left-UnsegmentedWhiteMatter    \
 wm-rh-bankssts                 \
 wm-rh-caudalanteriorcingulate  \
 wm-rh-caudalmiddlefrontal      \
 wm-rh-corpuscallosum           \
 wm-rh-cuneus                   \
 wm-rh-entorhinal               \
 wm-rh-fusiform                 \
 wm-rh-inferiorparietal         \
 wm-rh-inferiortemporal         \
 wm-rh-isthmuscingulate         \
 wm-rh-lateraloccipital         \
 wm-rh-lateralorbitofrontal     \
 wm-rh-lingual                  \
 wm-rh-medialorbitofrontal      \
 wm-rh-middletemporal           \
 wm-rh-parahippocampal          \
 wm-rh-paracentral              \
 wm-rh-parsopercularis          \
 wm-rh-parsorbitalis            \
 wm-rh-parstriangularis         \
 wm-rh-pericalcarine            \
 wm-rh-postcentral              \
 wm-rh-posteriorcingulate       \
 wm-rh-precentral               \
 wm-rh-precuneus                \
 wm-rh-rostralanteriorcingulate \
 wm-rh-rostralmiddlefrontal     \
 wm-rh-superiorfrontal          \
 wm-rh-superiorparietal         \
 wm-rh-superiortemporal         \
 wm-rh-supramarginal            \
 wm-rh-frontalpole              \
 wm-rh-temporalpole             \
 wm-rh-transversetemporal       \
 Right-UnsegmentedWhiteMatter   )

##set up your log file, where this will all go to
set log = $SUBJECTS_DIR/wmparc.oldatlas.stats

##set your DEMOG file here
set demog = ~jpacheco/Desktop/oasis_demogs.txt
}}}

This sets the subjects that this will be run on, the whole brain measure you want to use (ICV is in a different spot in each wmparc stats file, and has to be taken out seperately.  For the OASIS data we used Randy's eTIV value, which was included as part of the subject demographics file.  So this part of the script is commented out.)  The variable {{{vols}}} is set to be the aseg structures you wish to have volumes for.  In this scripts it is only the left and right hippocampus. The variable {{{ctxvols}}} is set to the wm parcellation structures in the cortex that you wish to have volumes for.  The variable {{{wmvols}}} is set to the wm parcellation structures in the white matter that you wish to have volumes for.   '''These names need to be typed exactly as they are in the colortable that is being used to generate this stats file.'''  The log file is set to whatever output file you wish to make, and the demographics file is a text file that contains demographics for the set of subjects you will run this script on.

'''Middle - grep the stats files'''<<BR>>
The middle of the script looks like this:

{{{
##***********RUN THE COMMAND***********##
echo Subject_ID id Age Gender MMSE CDR Delay eTIV $vols $ctxvols $wmvols>> $log


foreach s ($subjs)
set id = (`cat $demog | grep $s | awk '{print  $1}'`)
set age = (`cat  $demog | grep $s | awk '{print  $4}'`)
set gender = (`cat $demog | grep $s | awk '{print  $2}'`)
set mmse = (`cat $demog | grep $s | awk '{print  $5}'`)
set cdr = (`cat $demog | grep $s | awk '{print  $6}'`)
set delay = (`cat $demog | grep $s | awk '{print  $12}'`)
set etiv = (`cat $demog | grep $s | awk '{print  $9}'`)


set n=1
    foreach v ($vols)
    set svol_$n = (`cat $s/stats/wmparc.newatlas.stats | grep " $v " | awk '{print  $4}'`)
    @ n++
    end

set z=1

    foreach c ($ctxvols)
    set ctxvol_$z = (`cat $s/stats/wmparc.newatlas.stats | grep " $c " | awk '{print  $4}'`)
    @ z++
    end

set x=1
foreach w ($wmvols)
    set wmvol_$x = (`cat $s/stats/wmparc.newatlas.stats | grep " $w " | awk '{print  $4}'`)
    @ x++
    end
}}}

The first {{{echo}}} command puts the column headers into the log file.  The next group of {{{set}}} commands greps the demographics table to pull out the value for each subject.  The next three {{{foreach}}} loops grep the stats output file for each of the structures set in the first part of the script.  Each structure is saved as a seperate variable (i.e., {{{$vols_1}}}, {{{$vols_2}}}, {{{$vols_3}}}).

'''End - echo to log file'''

The end of the script looks like this:

{{{
echo $s $id $age $gender $mmse $cdr $delay $etiv $svol_1 $svol_2 $ctxvol_1 $ctxvol_2 $ctxvol_3 $ctxvol_4 $ctxvol_5 $ctxvol_6 $ctxvol_7 $ctxvol_8 $ctxvol_9 $ctxvol_10 $ctxvol_11 $ctxvol_12 $ctxvol_13 $ctxvol_14 $ctxvol_15 $ctxvol_16 $ctxvol_17 $ctxvol_18 $
txvol_19 $ctxvol_20 $ctxvol_21 $ctxvol_22 $ctxvol_23 $ctxvol_24 $ctxvol_25 $ctxvol_26 $ctxvol_27 $ctxvol_28 $ctxvol_29 $ctxvol_30 $ctxvol_31 $ctxvol_32 $ctxvol_33 $ctxvol_34 $ctxvol_35 $ctxvol_36 $ctxvol_37 $ctxvol_38 $ctxvol_39 $ctxvol_40 $ctxvol_41 $ctx
ol_42 $ctxvol_43 $ctxvol_44 $ctxvol_45 $ctxvol_46 $ctxvol_47 $ctxvol_48 $ctxvol_49 $ctxvol_50 $ctxvol_51 $ctxvol_52 $ctxvol_53 $ctxvol_54 $ctxvol_55 $ctxvol_56 $ctxvol_57 $ctxvol_58 $ctxvol_59 $ctxvol_60 $ctxvol_61 $ctxvol_62 $ctxvol_63 $ctxvol_64 $ctxvol
65 $ctxvol_66 $ctxvol_67 $ctxvol_68 $wmvol_1 $wmvol_2 $wmvol_3 $wmvol_4 $wmvol_5 $wmvol_6 $wmvol_7 $wmvol_8 $wmvol_9 $wmvol_10 $wmvol_11 $wmvol_12 $wmvol_13 $wmvol_14 $wmvol_15 $wmvol_16 $wmvol_17 $wmvol_18 $wmvol_19 $wmvol_20 $wmvol_21 $wmvol_22 $wmvol_2
 $wmvol_24 $wmvol_25 $wmvol_26 $wmvol_27 $wmvol_28 $wmvol_29 $wmvol_30 $wmvol_31 $wmvol_32 $wmvol_33 $wmvol_34 $wmvol_35 $wmvol_36 $wmvol_37 $wmvol_38 $wmvol_39 $wmvol_40 $wmvol_41 $wmvol_42 $wmvol_43 $wmvol_44 $wmvol_45 $wmvol_46 $wmvol_47 $wmvol_48 $wmv
l_49 $wmvol_50 $wmvol_51 $wmvol_52 $wmvol_53 $wmvol_54 $wmvol_55 $wmvol_56 $wmvol_57 $wmvol_58 $wmvol_59 $wmvol_60 $wmvol_61 $wmvol_62 $wmvol_63 $wmvol_64 $wmvol_65 $wmvol_66 $wmvol_67 $wmvol_68 $wmvol_69 $wmvol_70  >> $log

end
}}}

This part echoes all of the set variables into the log file, resulting in one row in a spreadsheet that has all the values for one subject.  If you were to add more structures to the list in the beginning you would need to be sreu to echo more variables into the log file in this section, by adding additional variables, (i.e., {{{$wmvol_71}}}, {{{$wmvol_72}}}, etc)

Once the log file is made you can import it to {{{gnumeric}}} and save it as an excel file.
