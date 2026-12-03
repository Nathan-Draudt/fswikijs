#acl CmetFcdGroup:read,write,delete,revert All:
''This page is readable only by those in the CmetFcdGroup.''

See also: CmetFcdProject

= FLENI Argentina FCD Collaboration =
<<TableOfContents>>

== Overview ==
This page describes the collaboration between FLENI, MGH and CorticoMetrics (Cmet).  FLENI is a foundation fighting against neurological disorders in children, based in Argentina http://www.fleni.org.ar (hint: Chromes language convert works nicely here).  CorticoMetrics is a company developing a software application for detecting FCD's, intended for clinical (hospital) usage.  MGH, namely the Laboratory for Computational Neuroimaging (LCN) at the Martinos Center for Biomedical Imaging at MGH, headed by Bruce Fischl, is subcontracted by CorticoMetrics to extend development of the freesurfer-based software for detecting FCD's developed by Bruce Fischl.

Involved are:

 * FLENI:
  * Mercedes Serra (MS)
 * MGH:
  * Bruce Fischl (BF)
  * Steve Stufflebeam (SS)
  * Allison Moreau (AM)
 * CorticoMetrics
  * Nick Schmansky (NS)
  * Emily Lindemer (EL)

The collaboration originated at RSNA 2016, where Mercedes Serra, of FLENI, presented work using FreeSurfer to identify FCDs based on observation of thickness differences across hemis.  The idea proposed by Nick Schmansky was to share code (eg. the software under development at MGH) and data in some manner to benefit the mutual efforts in this field (of detecting FCDs in MRI scans).

The project involves these basic elements:

 * MGH/Cmet provides to FLENI scripts for post-processing freesurfer recon'd data that produces cached-data for viewing thickness-difference FCDs, viewable in the freeview GUI.  FLENI can run the scripts and freeview/FCD tool on a set of subjects it has acquired to assess the tool and approach.  MGH provides help in ensuring the tools are running properly.
 * MGH provides FLENI (eg. Mercedes) training on how the FCD functionality in freeview is used, and how to use freeview to manually label FCDs.
 * FLENI may choose to manually label the FCDs (using freeview) in its existing dataset, and potentially provide this labelled data to MGH and Cmet to allow further development of the tool.  Labeled data is necessary for the improved FCD detection algorithm, which is based on a classifier (using not only thickness differences, but gm/wm intensity, gyral location, etc.).
 * Iteration of the above based on software improvements, and newly acquired data.
 * Publication goals To-be-determined.

== Basic Workflow ==
See [[FcdWorkflow]]


=== Data Import ===

=== FS Recons ===
||'''subjID ''' ||'''scandate ''' ||'''T1/T2 notes ''' ||'''stable6 20May2015 ''' ||
|| || || || ||
|| || || || ||
|| || || || ||

=== FCD Post-processing ===

=== Viewing FCD Results in freeview ===
||'''subjID ''' ||'''post-resection vol ''' ||'''notes ''' ||
|| || || ||
|| || || ||
|| || || ||

== Project Tasks ==
 * NS provides fcd-process-thickness.csh script to MS
 * 

== Status Notes ==
 *
 *
