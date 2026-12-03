#acl NickSchmansky:read,write,delete,revert All:

== Verification of Talairach Coordinates ==

The GUI tools tkmedit and tksurfer supply talairach coordinates for locations positioned by the cursor.  These coordinates originate from the transform calculated by the MINC tool '''mritotal''', which aligns the brain to the MNI305 brain (which is aligned to the Talairach-Tournoux atlas).

What assurance do we have that the tal coordinates supplied by the Freesurfer tools, and the labels associated with their locations, are accurate?  This is the question addressed here.

Independent of Freesurfer, alignment of an MRI scan to the Talairach atlas is a difficult problem.  A discussion of this, pertaining to the MNI305 brain, is found at this link:

 * http://www.nil.wustl.edu/labs/kevin/man/answers/mnispace.html

Further discussion of the problem, here pertaining to the 3D Talairach atlas created for the Talairach Daemon, is found at this link:

 * http://www.mayo.edu/bir/PDF/rajagopalan2-MI_04-pap.pdf

From these sources, and based on discussions with David Salat on this problem, it is unrealistic to expect a high degree of precision to accurately match a Freesurfer label to a Talairach label for a given tal coordinate.   However, one would expect at least a coarse alignment with matching labels for hemisphere, lobe and tissue type.  A check of this type can be made using the Talairach Daemon:

 * http://www.loni.ucla.edu/ICBM/ICBM_Daemon.html

which, for a supplied tal coordinate, returns a five-part label: hemisphere, lobe, gyrus, tissue type and Brodmann area.

To conduct a coarse-grained check of the tal coordinates supplied by the volume tool tkmedit and the surface tool tksurfer, for a single subject, the following was conducted:

Given a coronal slice (where four were selected, such that one plane intersected the frontal lobes, the next one intersected the temporal lobes, the next the parietal, and lastly the occipital), in each hemisphere, where grey matter / white matter segmentation appears clearly, three points where selected.  The first within the white matter, the next point radially outward to the grey matter, and the next point just outside the brain.  The line upon which these three points were selected was about 1 to 2 cm long.  For each of these points, the tal coords indicated by tkmedit were submitted to the Talairach Daemon (TD), and the returned label compared against that displayed in tkmedit.

The results of this for the subject bert are as follows:

<<BR>>
|| '''Frontal Lobe''' (coronal slice 166) ||
|| '''tal coord''' || '''tkmedit label''' || '''TD label''' || '''match?''' ||
|| -11 39 46 || Left-Cerebral-White-Matter || Left Cerebrum,Frontal Lobe,White Matter || yes ||
|| -13 40 50 || Left-Cerebral-Cortex || Left Cerebrum,Frontal Lobe,Grey Matter || yes ||
|| -14 41 55 || None || No data found || yes ||
|| 52 34 8 || Right-Cerebral-White-Matter || Right Cerebrum,Frontal Lobe,White Matter || yes ||
|| 57 34 9 || Right-Cerebral-Cortex || Right Cerebrum,Frontal Lobe,Grey Matter || yes ||
|| 62 34 9 || None || No data found || yes ||

<<BR>>
|| '''Temporal Lobe''' (coronal slice 128) ||
|| '''tal coord''' || '''tkmedit label''' || '''TD label''' || '''match?''' ||
|| -60 -9 -21 || Left-Cerebral-White-Matter || Left Cerebrum,Temporal Lobe,Gray Matter || '''no''' ||
|| -67 -9 -19 || Left-Cerebral-Cortex || No data found || '''no''' ||
|| -70 -9 -20 || None || No data found || yes ||
|| 55 -9 -29 || Right-Cerebral-White-Matter || Right Cerebrum,Temporal Lobe,Grey Matter || '''no''' ||
|| 62 -8 -29 || Right-Cerebral-Cortex || No data found || '''no''' ||
|| 64 -8 -30 || None || No data found || yes ||

<<BR>>
|| '''Parietal Lobe''' (coronal slice 79) ||
|| '''tal coord''' || '''tkmedit label''' || '''TD label''' || '''match?''' ||
|| -33 -40 61 || Left-Cerebral-White-Matter || Left Cerebrum,Parietal Lobe,Gray Matter || '''no''' ||
|| -33 -40 67 || Left-Cerebral-Cortex || No data found || '''no''' ||
|| -33 -39 70 || None || No data found || yes ||
|| 52 -41 51 || Right-Cerebral-White-Matter || Right Cerebrum,Parietal Lobe,Gray Matter || '''no''' ||
|| 58 -41 50 || Right-Cerebral-Cortex || No data found || '''no''' ||
|| 61 -40 53 || None || No data found || '''no''' ||

<<BR>>
|| '''Occipital Lobe''' (coronal slice 47) ||
|| '''tal coord''' || '''tkmedit label''' || '''TD label''' || '''match?''' ||
|| -36 -81 0 || Left-Cerebral-White-Matter || Left Cerebrum,Occipital Lobe,White Matter || yes ||
|| -43 -82 -5 || Left-Cerebral-Cortex || Left Cerebrum,Occipital Lobe,White Matter || '''no''' ||
|| -45 -83 -7 || None || Left Cerebrum,Occipital Lobe,Gray Matter || '''no''' ||
|| 46 -78 10 || Right-Cerebral-White-Matter || Right Cerebrum,Occipital Lobe,Gray Matter || '''no''' ||
|| 53 -78 6 || Right-Cerebral-Cortex || Right Cerebrum,Occipital Lobe,White Matter || '''no''' ||
|| 58 -78 5 || None || No data found || yes ||

It appears from this analysis that the tal coordinates supplied by Freesurfer are not very accurate, although this was not quantified.  The differences appear to be greater than 2cm in some parts though.

An assessment of the tal coords supplied by tksurfer (surface model) needs to be conducted. 

An assessment of an averaged subject also needs to be performed.


