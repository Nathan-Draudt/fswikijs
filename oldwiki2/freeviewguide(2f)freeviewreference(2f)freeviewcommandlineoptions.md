||Up to FreeviewGuide ||Back to [[FreeviewGuide/FreeviewReference/FreeviewMenus|FreeviewMenus]] ||

#  Command Line Options 
|| Argument || Meaning ||
|| -v || load a volume file ||
|| -l || load a a label file ||
|| -dti  || load one or more dti volumes ||
|| -f || load a surface ||
|| -w || load waypoints ||
|| -r || use when loading multiple volumes, which includes a non-resampled rotated volume* ||
||  ||  ||

*The -r flag should be used if a registration matrix was applied to at least one of multiple volumes being loaded up in Freeview.  For instance, the headers are the same for all volumes, but one or more of the volumes were rotated and have not been resampled into the same space as the first volume specified in the Freeview command.  By default, Freeview will display a volume in it's native coordinate space (no reslicing).  
