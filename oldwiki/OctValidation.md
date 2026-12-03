#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN-Exvivo/SitePages/OCT.aspx

----
<<BR>>
<<BR>>







= OCT =
== Data Location ==
There are currently 2 directories where OCT-related data is stored. 
{{{
/cluster/oct
/cluster/exvivo/rock/4/users/hires/OCT_Studies
}}}

It looks like the 1st is where Caroline stores all her OCT-related work and the 2nd is a directory organized by brain region with just the final polished OCT data.

A spreadsheet with the samples OCT has been done on for the P41 grant is here:
{{{
/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/OCT_samples.xls
}}}

Another which is associated with the Hippocampus project is here:
{{{
/cluster/exvivo/rock/4/users/hires/OCT_Studies/Hippocampus/Hippocampus_OCT_cases.gnumeric
}}}

=== OCT Files ===
Abs2.tiff
Abs.tiff
filtMIP.tiff
filtSumMIP.tiff
filtSum.tiff
Intercept2.tiff
Intercept.tiff
MIP.tiff
Sum.tiff


== Commands used ==
Downsample OCT:
{{{
mri_convert -ds 8 8 1 WholeI27_filtSum_oriented.mgz WholeI27_filtSum_oriented.DS8.mgz
}}}


Nissl with boundary labels:
gimp /autofs/cluster/exvivo/rock/4/users/hires/temporalneocortex/I27/Whole/histo/Nissl/I27_Nissl_40_wText.xcf

== OCT Prep ==

=== flatfacing image for oct ===

see the instructions here:
{{{
/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/Lab_Protocols/Sectioning
}}}
Microtome_frozen_section_cutting.doc

You should only collect about 15-25 sections per sample.  Discuss with Jean/Caroline where the best place to stop sectioning is.  You should collect a picture before each slice is taken and then one aftery ou have finished collecting all sections.  To take pictures, you should follow these guidelines:
{{{
/autofs/cluster/exvivo/rock/4/users/hires/exvivo_data_collection/Lab_Protocols/Sectioning/Microtome_Picture-Taker.pdf
}}}
