#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/TBI-Trauma-Project.aspx
----
<<BR>>
<<BR>>



= TBI Project Diffusion "Green" Problem =
Related pages:

[[TraumaProject|Trauma project wiki]] The TBI (i.e. Trauma) Project wiki page is the central location for all information about the project.

[[http://www.nmr.mgh.harvard.edu/~almoreau/tbi/tbi_diffusion|Diffusion data website]] The diffusion data can be viewed on this website. It includes for each subject: snapshots of individual directions, as well as snapshots and a gif of the primary eigenvector color maps.

Spreadsheet rating diffusion directions-

{{{
/cluster/exvivo2/edlow/NOTES/diffusion_directions_ghosting.xlsx
}}}
----
'''Summary:'''  The "green" problem is that for many of the brains and for much of the the  volume in those brains we see predominantly tracts running A-P and miss  other tracts that should be there.

I don't think there is a conclusion yet on the bad directions. Brian suggested plotting them on a sphere to check what they look like.

I do not think bad directions necessarily means more green: EXC007, a control, has the pronounced A-P green but no directions rated "bad". EXC008, a TBI, only has 3 "bad" directions but the diffusion data looks like a green grid. EXC010, a TBI, is completely green and has 24 "bad" directions. EXC011, a TBI, has the most bad directions, 27, but it has the red/blue problem.

I believe Anastasia tried reconning EXC005, the TBI case from before my time where the data was terrible, without that data set's bad directions. My understanding was that the data was still considered unusable. Brian or Anastasia, feel free to chime in. I do not believe Anastasia has tried rerunning the diffusion processing without these bad directions before she left for Spain.

The bad directions were consistent, but I'm not sure how to tell if they were AP or perpendicular to AP based on the individual images. It would probably be easiest to see that plotted on a sphere.

''more to be added by Allison M...''

The conclusion from looking at how many directions have ghosting was that  probably the ghosting and the orientation bias are separate issues.

----
=== Test experiments to figure out cause of "green" problem ===
scan slot- Thurs. 7/30/15- Sat. 8/1/15

 1. regular orientation @ lower resolution
 1. brain rotated 20 deg. @ lower resolution WITHOUT rotating slice prescription
 1. brain rotated 20 deg. @ lower resolution WITH rotating slice prescription

- using EXC007 (control- no ghosting but green problem)

- may also run experiments on ghosting (Brian asked Jenn if any suggestions)
