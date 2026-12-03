#acl BirnGroup:read,write,delete,revert All:

= Auditory Cortex =

''This page is readable only by those in the BirnGroup.''

This project attempts to find a highly myelinated area in the primary auditory cortex, in vivo, using multiple contrasts of MRI (eg MPRAGE and T2-SPACE). It has been carried out from April to June in 2008 by [[ChristianWasserthal]] under [[BruceFischl]].

<<TableOfContents(2)>>

= location of the data =

All the data that has been acquired can be found here:
{{{
/autofs/space/brainiac_002/users/cwassert/ac_project/
}}}

The subjects are: 'cw', 'sk', 'tw' and 'cy'.

|| '''resolution''' || '''protocol''' || '''purpose''' || '''naming convention''' ||
|| 1.00mm || MPRAGE || for recon-all || $SUBJECT/mri/orig/001.mgz ||
|| 0.50mm || MPRAGE || as first contrast || $SUBJECT/mri/MPR_500um_avg_register.mgz ||
|| 0.75mm || T2-SPACE || as second contrast || $SUBJECT/mri/T2_SPACE_750um_avg_reg.mgz ||

= segmentation =

== setting up the environment ==
First, you have to make sure that java is available. You need at least java 1.5.
{{{
bash $ java -version
   java version "1.4.2"
   gcj (GCC) 3.4.6 20060404 (Red Hat 3.4.6-9)
   Copyright (C) 2006 Free Software Foundation, Inc.
   This is free software; see the source for copying conditions.  There is NO
   warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
bash $ PATH=/usr/pubsw/packages/java/current/bin:$PATH
bash $ java -version
   java version "1.5.0_07"
   Java(TM) 2 Runtime Environment, Standard Edition (build 1.5.0_07-b03)
   Java HotSpot(TM) Server VM (build 1.5.0_07-b03, mixed mode)
bash $
}}}

The next thing is setting up the usual variables...
{{{
bash $ SUBJECTS_DIR=/autofs/space/brainiac_002/users/cwassert/ac_project
}}}

Now you would have to run "recon-all -all" and register your hires-data
to the segmentation. But these steps have already been done.

== running the segmentation ==

The following script has been run to process the first three subjects.

{{{
#!/bin/sh

PATH=/usr/pubsw/packages/java/current/bin:$PATH
cd /autofs/space/brainiac_002/users/cwassert/ac_project

for SUBJECT in cw cy sk tw ; do

  for HEMI in lh rh ; do

    sh software/start.sh --subjects-dir "$PWD" --subject "$SUBJECT" --hemi "$HEMI" \
      --contrast MPR_500um_avg_norm_registered.mgz --contrast T2_SPACE_750um_avg_norm_reg.mgz \
      --export-projections --export-in A1 --export-out notA1 --export-pmap likelyA1 --gnuplot-dir trash || exit

  done

done
}}}

Here is a list of available parameters:

{{{
bash $ cd /autofs/space/brainiac_002/users/cwassert/ac_project
bash $ sh software/start.sh --help

usage: 
  sh software/start.sh [parameters]

input parameters:
  -d [dir]    --subjects-dir [dir]    overrides $SUBJECTS_DIR env.
  -s [name]   --subject [name]        the name of the subject
  -m [lh/rh]  --hemi [lh/rh]          set the hemisphere
  -c [file]   --contrast [file.mgz]   repeat this parameter multiple times
                                      (either relative to $S/mri or absolute)

algorithm / fine-tuning:
  -a [int]    --aparc [int]           seed reg. from aparc (default: 13145750)
  -l [name]   --input-label [name]    seed reg. is $S/label/$HEMI.[name].label
  -t [float]  --threshold [float]     threshold for the input-label
  -i [int]    --iterations [int]      number of iterations (default: 7)

output parameters:
  -j          --export-projections    write a label for each contrast
  -e [name]   --export-in [name]      write label for final 'inside' region
  -o [name]   --export-out [name]     write label for final 'outside' region
  -p [name]   --export-pmap [name]    export the probability map as label
  -g [dir]    --gnuplot-dir [dir]     create files for gnuplot here
                                      (either relative to $S or absolute)

miscellaneous parameters:
  -v          --verbose               be extra verbose
  -q          --quiet                 be quiet (overrides -v)
  -h          --help                  show this help and exit

comments:
  - $S refers to the directory $SUBJECTS_DIR/$SUBJECT
  - all exported labels will be named $S/label/$HEMI.[name].label
  - some files will be created in $S/tmp
}}}

== intentionally left out ==
The following features have not been implemented into this interface,
but are somewhat present in the actual program. (They can easily be
added on request.)
 * The profiles generated have always 20 layers and are stored in a format useless to non-java apps. Also the averaging is always done from the 2nd through the 12th layer.
 * There is no way to add overlays (such as curvature) as feature.
 * The outside region is always found by dilating the inside-region 5 times.

= visualisation =

== visualisation with gnuplot ==
If the feature-space is 2 or 3 dimensional, scripts for gnuplot have
been created along with the data files. In my example it is 2d.

In the example shown above, the gnuplot-files have been stored in the
'trash' folder.

{{{
bash $ SUBJECTS_DIR=/autofs/space/brainiac_002/users/cwassert/ac_project
bash $ SUBJECT=cw
bash $ HEMI=lh
bash $ cd $SUBJECTS_DIR/$SUBJECT/trash
bash $ sh plot2d.sh $SUBJECT $HEMI
}}}

You can also call 'draw2d.sh' to create corresponding images such as this:


{{ attachment:cw-lh_feature-space.png }}

== visualisation with OpenGL ==
3d visualisation is realized using [[https://jogl.dev.java.net/|JOGL]],
which is available for a couple of operating systems, but only bundled
for x86 and x86_64 GNU/linux.

{{{
bash $ cd /autofs/space/brainiac_002/users/cwassert/ac_project
bash $ sh software/vis.sh --help

usage: 
  sh software/vis.sh [parameters]

parameters:
  -d [dir]    --subjects-dir [dir]      overrides $SUBJECTS_DIR env.
  -s [name]   --subject [name]          the name of the subject
  -m [lh/rh]  --hemi [lh/rh]            set the hemisphere
  -f [name]   --surface [name]          add this surface to the list
  -o [name]   --overlay [name] {range}  add this label/overlay as color map
  -l [name]   --label [name]            add this label as a loop
  -a [int]    --aparc-region [int]      add this aparc-region as a loop
  -q          --quiet                   be quiet
  -h          --help                    show this help and exit

comments:
  - surface names: white, pial, inflated, sphere, ...
  - overlay names: none, aparc, sulc, curv, thickness, ...
  - all labels must be named $SUBJECTS_DIR/$SUBJECT/label/$HEMI.[name].label
  - you can specify multiple surfaces, overlays, labels and aparc-regions
  - the {range} parameter is optional, and has the form -2:10.5

keys:
  arrow keys      - rotation
  +/-             - zoom in/out
  space/backspace - next/previous modality*
  Q/A             - save/load current transform (in /tmp)
  S               - take screenshot (current working directory)
  W               - wireframe mode (WARNING: slow; only for 'none'-overlay)
  C               - backface culling off/on
  
  * for N surfaces and M overlays you will have N*M modalities.

}}}

To show, for instance, the mprage-projection the t2space-projection and
the inside-region on the inflated surface, you would type:
{{{
bash $ sh software/vis.sh -s cw -m lh -f inflated \
  -o MPR_500um_avg_norm_registered -o T2_SPACE_750um_avg_norm_reg -l A1
}}}
{{ attachment:cw-lh-t2space.png }}

== intentionally left out ==
The following features have not been implemented into this interface,
but are somewhat present in the actual program. (They can easily be
added on request.)
 * There is no 2d visualisation (slices)
 * No support for Mac/Solaris/Windows
 * All label-regions are black.
 * The color-scale colors can not be changed.

= edge flipping =

Does not belong here, but is part of the software bundle. Not Documented.

= known bugs =
 * Some of the label files created contain the numeric value 'NaN'. Points like that should rather be left out.
 * In case you actually have a Mac/Solaris/Windows system, you might have to make a few changes to the scripts
