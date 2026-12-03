#acl WikiUserGroup:admin,read,write,delete,revert All:

== Clinical Workstation Project: Meeting Notes ==

''[[ClinicalWorkstation|up]]''

<<TableOfContents(3)>>

=== 24 Jan 2012 ===
''Attendance: BF, CC, NS''

==== NS notes: ====
 * discussed CCs work on OpenMP.  significant speedup possible. will provide preliminary code for dev.
 * CC and NS met with Otto Rapalino at MGH reading room to discuss his workflow and needs.  he values the registered timepoint images, and would like to see a server which does the registration based on selection of images from existing PACS interface (Impax).  would continue to do measurements using existing tools, so no custom gui is necessary.  would like to write the registered images back into the PACS for later viewing.

==== CC notes: ====
Nick Schmansky, Otto Rapalino, Cait Crawford

Otto met us in the MGH Radiology reading room and first took us through
some of the painpoints and what he saw as requirements.

 * He would like to have the co-registration
 * He would like to have tumor segmentation
 * He would like to have cortical thickness msmts

For the remainder of the discussion we focused on the co-registration
capability for tumor measurements.

The scan comes off the scanner and goes directly into the PACS system.  At
that point the radiologist can load the scan to do measurements and compare
with previous scans.  The measurements for all the scans are done at that time.
There didnt seem to be any data provenance or keeping a record of the
measurements previously done with the scan.  Otto indicated that previous
measurements could be found in notes outside the scan if the doctor
wanted to see those.

We talked about whether or not it would be worthwhile to configure the scanner
to send the data directly to a "workstation" in addition to the PACS system.
This step would have to be added to the workflow.  Another way to get the image
onto the "workstation" would be to when the image is called up in the PACS to
use the PACS menu to send the image to the "workstation".

Otto wants the ability to select the images that are co-registered. Whether it
is completely manual, or to do it by a range of dates, or even something like
"the last 4 studies".  Then when the co-registered images are created, he would
like the ability to do the measurements and then potentially create a new set
of co-registered images with new selected studies based on what he sees.  So
there needs to be some kind of interaction between user and selection of
images.  This does not mean that the co-registration has to be done in exact
"real time" but it shouldnt be overnight either.  When he got to a set of
co-registered images he was happy with, he would want to send those images,
with appropriate DICOM headers to indicate provenance to the PACS system
so that he could bring them up to share in consultations and conferences.

He really would like to get access to the co-registration tools locally
with his PACS so he can start to run some test cases.  We talked about the
GUI to select images for registration as well and the imaging tool on the
workstation did not have to be that sophisticated or automated.  Enough to
have variety in the images that were selected and also to be able to do some
measurements.  He thought we could refine the GUI as well as the workflow once
we got the basics of getting data out of the PACS and putting data back into
the PACS as well as showing the usefulness of the co-registration tools.

He thought that at most they would be using this for 10 subjects a week, so
something that could easily be handled by a single 1U dual socket server.

He said he has not had any issues about getting data back into the PACS, we
just need to have the correct header in the DICOM to make sure its clear where
the data came from.

I would suggest the following as a first pass workflow:

 1. Scan data sent to PACS

 2. User selects scan data for subject sent to "Workstation"

 3. Clinician queries all scans on the "Workstation" (including any saved co-registered images as an option) and a GUI with file ID, date, some notes, and thumbnail of images comes up

 4. Clinician selects images for co-registration (manual, range of dates, etc.)

 5. Clinician refines the image selection for co-registration

 6. Clinician takes measurements on co-registered images and this data can be added locally to workstation file system (HIE format?) we need to provide the option to look at multiple images at once including original DICOM, previously co-registered, etc.

 7. Clinician has co-registered images sent back into PACS with appropriate DICOM header and images are also saved on Workstation

 8. At the PACS workstation, using PACS tools, take measurements and add to EMR notes as appropriate

Two of the things that we will have to standardize quickly with Otto will be the naming convention of co-registered files when they are saved in the system
as well as the DICOM header information for co-registered data (e.g. what meta data is required). 

Once this workflow is operational and useful, we can look at having some kind of workflow where when specified, images are sent directly to the workstation
from the scanner.

We need to understand what the policies are for deleting images on the workstation as well, doing backups/restores, etc.

We need to understand how to set up a Linux server that can "talk" to the PACS system to receive files.  Otto showed us a Windows server.  Wonder how they
react to Linux.

Otto re-iterated at the end of the talk that co-registration was the first step for their "Clinical Analytics Workbench".  He would definitely want cortical thickness and tumor segmentation as well.

----



=== 17 Jan 2012 ===
''Attendance: BF, CC, NS, RP, RW''

==== NS notes: ====
 * discussed RPs work with PACS-interfaced work stream at Childrens.  seems like we should build upon his workstream.  also got demo of WebGL-based viewer.


----



=== 10 Jan 2012 ===
''Attendance: BF, CC, NS, AvdK, MR''

==== NS notes: ====
 * discussed client-server architecture (vs solo-workstation)... in agreement that client-server offers several advantages
 * discussed who might be knowledgeable on PACS as well as the existing user enviro
 * need to create a two-page system architecture, once we've sat-down with end-users to define how current workflow works and what that end-user wants and will find tolerable.
 * decided that an onsite viewing of end-user workflow is critical to moving forward

==== CC notes: ====
The high level idea is to provide an "easy to use", easy enough that it
gets users to switch from existing methods/tools to the new workstation,
method/tools for doing distance measurements more accurately for longitudinal
studies in the clinical setting.

Some immediate questions we need to get answers for:

1. What is the current "System Architecture" for the "Reading Room",
including what PACS system is in use, any database or network topology
information, required storage and filesystems, security measures, etc.

2. What is the current "use case" of the "Reading Room"?  What does it take
from the time the image is acquired to the clinical results?  Need to get
the details so we can draw out a workflow and then determine what the
painpoints are and how it relates to objectives.

3. What do the users like about the UI?  What do they hate about the UI?
What would make life easier in the UI if we could dedicate a workstation
to just this task?

4. What is the actual result of the distance measuring for all the images and
how is it formatted and stored?

5. How much time does each of the substeps in the workflow take?  What can
we optimize with our solution and what will be the new perceived
"bottlenecks" with our solution.

==== BF notes via NS: ====
From R. Pienaar email: "This dovetails quite nicely into our efforts at CHB to provide web-based tools for collecting data from the PACS and running them through a set of "pre-canned" pipelines.  I have scripts/tools that can query/retrieve from PACS (both the CHB and MGH). Putting analyzed output back into PACS is more tricky -- not technically, but operationally. "Write" access to PACS falls under the domain of Radiology IT and I had never been able to convince them to allow my automated tools to have push access. But, I have the tools that can "re-dicomize" analyzed data and can push out to any arbitrary PACS, which is almost-half the battle."

==== MR notes ====
In a seperate meeting discussed mri_robust_register and mri_robust_template. Speedup might be possible in the QR factorization for the iteratively reweighted least squares approach (affecting both binaries). Code in mri_robust_register/Regression.cpp function: getRobustEstWAB calling getWeightedLSEst calling QR factorization from VNL library.

Corse level parallelization might be possible in robust_template to run all registrations in parallel. Further ideas: reduce number of voxels by randomly subsampling, stay on lower resolutions, adjust threshold for termination criteria, fix saturation parameter.
