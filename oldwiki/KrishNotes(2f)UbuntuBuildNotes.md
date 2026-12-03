#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Krish-Notes.aspx
----
<<BR>>
<<BR>>


All these things are done in 'fsnightly' login with 'brain.map' password in laptop 'nmrclass26':

* created `/data/freesurfer` writable by `fsnightly` and the group `freesurfer` (note that /data is the SSD drive in the HD )

* created `/data/freesurfer/build/trunk/ `

* followed instructions in http://surfer.nmr.mgh.harvard.edu/fswiki/ReadOnlyCVS and checked out the dev tree in the above directory

* created `/data/freesurfer/pubsw/packages`

for a lot of packages the sources are in http://www.freesurfer.net/pub/dist/fs_supportlibs/src/

== Building Packages ==


{{{sudo apt-get install automake libtool libxaw7-dev libxml2-dev }}}

=== building MNI ===

changed {{{/usr/include/time.h}}} to have 
{{{
#ifndef CLK_TCK
#define CLK_TCK CLOCKS_PER_TICK
#endif
}}}

changed {{{::conj to std::conj}}} in one of the source files {{{EBTKS-1.4-src/template/MatrixSpec.cc}}}

Properly copied Getopt/Tabular.pm to a path which the build system could understand

=== building Petsc ===

fairly straightforward with {{{build_petsc.sh}}} bundled with {{{petsc-2.3.2-p6.tar.gz}}}

=== building tcltcktixblt ===

straightforward with the bundled script provided in the fs_supportlibs/src director

=== building tiffjpegglut ===

straightforward with the bundled script. had to install libxi-dev from ubuntu rep.

=== building Qt ===

straightforward

=== building itk ===

getting {{{ptrdiff_t does not name a type}}} error
solution: add {{{#include<stddef.h>}}} to {{{itkObject.h}}}

in addition set ITK_USE_REVIEW
to ON

=== building vtk ===

getting {{{ptrdiff_t is undefined}}} error
solution : add {{{ using std::ptrdiff_t}}} in the offending .cxx file

followed README_VTK.txt guide written by Nick

Also, need to enable VTK_USE_QT variable. '''So QT has to be built before VTK'''

=== building FLTK ===

straightfowrad

=== building VXL ===

straightforward with Nick's instructions

=== building KWWidgets ===

''Install only after VTK''
Using Nick's instructions


== building FreeSurfer ==

----

removed gradient_unwarp references from configure.in and Makefile.am 

----

have to {{{cp /usr/bin/libtool ./}}} in {{{./dev}}} every time.need to investigate this further 

----

problem: getting undefined reference to XmuLookupStandardColormap
solution: 

added $(X_LIBS) at the end of LDADD in stim_polar and mris_show, mri_probedicom Makefile.am
added $(GLU_LIBS) at the end of LDADD in tkmedit/Makefile.am
added $(GLU_LIBS) at the end of LDADD in tksurfer/Makefile.am

----

added {{{mris_volmask_vtk_CXXFLAGS=$(AM_CXXFLAGS) -Wl,-rpath,$(VTK_LIB)}}} to the VTK section of Makefile.am of mris_volmask
did the same for the GEMS binaries which require VTK.. like
{{{
kvlEvaluateSegmentation_CXXFLAGS = $(AM_CXXFLAGS) -Wl,-rpath,$(VTK_LIB)
}}}

same for orient_mri/, freeview/

----

in configure.in, in the ITK section, added
{{{
  $ac_itk_libraries/libITKStatistics.a \
}}}
configure command"
{{{
./setup_configure && ./configure --prefix=/data/freesurfer/build/freesurfer --disable-Werror --x-libraries=/usr/lib/x86_64-linux-gnu --x-includes=/usr/include/X11 && cp /usr/bin/libtool ./
}}}

----

tk tools are problematic:
First step towards solution: see http://www.tek-tips.com/viewthread.cfm?qid=1619488
Problem:
{{{
Many people, including me, get this enormous runtime error after properly installing tcl/tk:

/home/me/dev/tk8.4.0/lib/tk8.4/tk.tcl: no event type or button # or keysym
  no event type or button # or keysym                                            
      while executing                                                            
  "bind Listbox <MouseWheel> { 
}}}

Solution: http://sourceware.org/ml/insight/2009-q1/msg00010.html
Physically patch {{{tk/generic/tk.h and tk/generic/tkEvent.c}}}
and build tcltkblttix again
{{{
Index: tk/generic/tk.h
===================================================================
RCS file: /cvs/src/src/tk/generic/tk.h,v
retrieving revision 1.5
diff -u -p -r1.5 tk.h
--- tk/generic/tk.h	21 Jan 2003 20:24:42 -0000	1.5
+++ tk/generic/tk.h	26 Feb 2009 17:13:32 -0000
@@ -650,17 +650,15 @@ typedef struct Tk_GeomMgr {
  *
  *---------------------------------------------------------------------------
  */
-#define VirtualEvent	    (LASTEvent)
-#define ActivateNotify	    (LASTEvent + 1)
-#define DeactivateNotify    (LASTEvent + 2)
-#define MouseWheelEvent     (LASTEvent + 3)
-#define TK_LASTEVENT	    (LASTEvent + 4)
+#define VirtualEvent	    (MappingNotify + 1)
+#define ActivateNotify	    (MappingNotify + 2)
+#define DeactivateNotify    (MappingNotify + 3)
+#define MouseWheelEvent     (MappingNotify + 4)
+#define TK_LASTEVENT	    (MappingNotify + 5)
 
 #define MouseWheelMask	    (1L << 28)
-
 #define ActivateMask	    (1L << 29)
 #define VirtualEventMask    (1L << 30)
-#define TK_LASTEVENT	    (LASTEvent + 4)
 
 
 /*
Index: tk/generic/tkEvent.c
===================================================================
RCS file: /cvs/src/src/tk/generic/tkEvent.c,v
retrieving revision 1.5
diff -u -p -r1.5 tkEvent.c
--- tk/generic/tkEvent.c	21 Jan 2003 20:24:43 -0000	1.5
+++ tk/generic/tkEvent.c	26 Feb 2009 17:13:32 -0000
@@ -77,7 +77,7 @@ typedef struct TkWindowEvent {
  * Array of event masks corresponding to each X event:
  */
 
-static unsigned long eventMasks[TK_LASTEVENT] = {
+static unsigned long realEventMasks[MappingNotify+1] = {
     0,
     0,
     KeyPressMask,			/* KeyPress */
@@ -115,7 +115,10 @@ static unsigned long eventMasks[TK_LASTE
     0,					/* SelectionNotify */
     ColormapChangeMask,			/* ColormapNotify */
     0,					/* ClientMessage */
-    0,					/* Mapping Notify */
+    0					/* Mapping Notify */
+};
+
+static unsigned long virtualEventMasks[TK_LASTEVENT-VirtualEvent] = {
     VirtualEventMask,			/* VirtualEvents */
     ActivateMask,			/* ActivateNotify */
     ActivateMask,			/* DeactivateNotify */
@@ -734,7 +737,21 @@ Tk_HandleEvent(eventPtr)
      */
 
     handlerWindow = eventPtr->xany.window;
-    mask = eventMasks[eventPtr->xany.type];
+
+    /*
+     * Get the event mask from the correct table. Note that there are two
+     * tables here because that means we no longer need this code to rely on
+     * the exact value of VirtualEvent, which has caused us problems in the
+     * past when X11 changed the value of LASTEvent. [Bug ???]
+     */
+
+    if (eventPtr->xany.type <= MappingNotify) {
+	mask = realEventMasks[eventPtr->xany.type];
+    } else if (eventPtr->xany.type >= VirtualEvent
+	    && eventPtr->xany.type<TK_LASTEVENT) {
+	mask = virtualEventMasks[eventPtr->xany.type - VirtualEvent];
+    }
+
     if (mask == StructureNotifyMask) {
 	if (eventPtr->xmap.event != eventPtr->xmap.window) {
 	    mask = SubstructureNotifyMask;

}}}
