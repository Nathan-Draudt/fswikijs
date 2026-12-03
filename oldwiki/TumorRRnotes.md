#acl NickSchmansky:read,write,delete,revert All:

= Tumor Robust Register =

=== Project Title ===

    max 81 chars

    5 April 2013 submission:

        !AutoRegister: A system for enhancing the accuracy of tumor change detection 

=== Application Filing Name ===

    5 April 2013 submission:

        Tumor change assessment system 

== TODO ==

 * Statement of Intent (Robert Singleton, need budget)
 * Consortium/Contractual Arrangement (Robert Singleton)
 * Facilities letter
 * Budget
 * Letters of Support and Biosketches
  * Otto Rapalino
  * Steve Stufflebeam
  * Elizabeth Gerstner
  * Gordon Harris
  * Martin Reuter
  * Oliver Hinds
  * Andre Van der Kouwe
  * Keith Heberlein (Siemens)
  * Susan Belanich

== Notes ==

called NIC PO Greg Evans on 14 Nov 2012 and talked about utility of what we are proposing. he was positive about it.  http://sbir.cancer.gov/

gordon harris - rr segmentation validation

otto, steve, elizabeth? - validation work: labeled images using Macdonald and RANO criteria

letter of support from keith (?) at siemens

phase I:
 * laptop as dicom server to allow pulling first timepoint, running rr, creating/sending slice prescription
 * parallelization, transferrable later for scanner code port
 * 'localizer' sequence (needs a better name) is 2mm iso and takes about a minute, under a minute to register and commercial target is 10secs or less.
 * need to quantify whether rr-prescription is better than auto-align
 * mention other applications besides tumor (lesions, ventricular volume)
 * validation is dependent on acquring data, hence two-year timeline allowing post-development

phase II:
 * create a dll to run on siemens scanner
 * allow import of first timepoint from another scanner type
 * validation on larger data set and multiple disease types

narrative:

each time a patient is imaged in a scanner, the image slice plane of the tumor will be different, which results in unrecoverable errors in measurement.  this can be prevented if subsequent scans (after the first) are aligned with the first scan.  to do this requires an image registration method that is fast and immune to tissue changes, and for this registration information to guide the alignment of the subsequent scan while the patient is in the scanner (following a scanner 'slice prescription' protocol).  the result is much finer tumor size change detection.

bruce: "In this case, we are considering a grant on tumor monitoring, focusing on the robust registration that Martin developed which we believe is the best current technology in the world for registering serial images in which there is real anatomical change. Our preliminary plan is to build an auto-align type procedure that uses images from a previous scan session registered to a scout image to allow the slice prescription in the current session to be identical to the previous one. Our hypothesis is that using this procedure will greatly reduce the error bars on methods assessing change in tumor volume such as the MacDonald criteria."


summary:

the size of a brain tumor is monitored via MRI scans separated in time (months).  a radiologist determines the change in size of the tumor in each scan .   the problem is that the image plane of the tumor will not be the same each time a patient enters a scanner and because of this, the 

to construct MRI image registration software to allow for alignment of multi-timepoint imaging data such that the error in brain tumor measurements due to slice-plane misalignment is reduced. 
