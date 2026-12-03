'''Index''' <<TableOfContents>>

= Name =
mris_volume

= Synopsis =
mris_volume <surface_file_name>

= Arguments =
== Positional Arguments ==
|| <surface_file_name> || Surface ||

== Optional Flagged Arguments ==
|| -v || verbose terminal output ||

= Description =
This program computes the volume of the given closed surface using a divergence formula. The units are mm^3. 

= Example =
{{{
mris_volume lh.pial
}}}
This command would output the volume of everything enclosed by the left pial surface. 

= Bugs =
None

= See Also =
[[mris_wm_volume]]

= Links =
FreeSurfer, FsFast

= Reporting Bugs =
Report bugs to < analysis-bugs@nmr.mgh.harvard.edu >
