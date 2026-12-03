#acl ExvivoGroup:read,write,delete,revert All:
= Ex-vivo Projects =
Below are links to all wikis associated with ex vivo projects.

== Documentation & Procedures ==
 * ExvivoPrep - what to prepare/know before going into the scan; how to tune coils
 * ExvivoScanning - general info & troubleshooting tips for scanning
 * ExvivoCoils - details of coils, their capabilities, past QA values, & photos of the coils in "good" condition
 * ExvivoDataCollection - information on documentation of exvivo scans and protocols
 * ExvivoHistory - conglomeration of notes about various tests and trials of the exvivo lifestyle
 * ExvivoTroubleshooting - notes on current difficulties with processing exvivo data
 * ExvivoTransport - info on transporting/shipping exvivo brains
 * WetLab - wealth of information on wet lab procedures
 * Fomblin - review of scanning ex vivo brains in Fomblin

== Data Processing ==
 * ExvivoDataProcessing - details on processing Bay 3 and Bay 5 exvivo data
 * ExvivoCommands - general info for anyone on commands used with exvivo data
 * OfflineRecon - for processing offline recons of 7T streamed data
 * ExvivoRecons - details on processing high res ex vivo data and performing a recon on the low res data
 * HistoRegister - details on how to register histo slides to blockface images
 * SolenoidScans - details on how to process solenoid scans
 * ExvivoDiffusion - some info on how to process exvivo diffusion data
 * ExvivoScripts - a list of all existing exvivo scripts
 * ExvivoRecon - wiki with instructions on how to recon exvivo data that is viewable by all (ExvivoRecons is only visible to the ExvivoGroup & might have scripts we are not ready to release to the public)
 * HistoricalExvivoLowresRecon - previous versions/methods of processing surface recons on exvivo data 

== Specific Projects ==
=== Current ===
 * LillaProjects - all of Lilla's projects, including the exvivo acquisitions
 * P41Project - details on the P41 renewal project (2014-2019)
 * TraumaProject - wiki page for exvivo traumatic brain injury project
 * AxCaliber - unfunded project with Susie Huang
 * AutismProject - unfunded project with Kathy Rockland
 * OctStudies - a list of all projects where OCT is being done; see notes on OctValidation wiki & delete if it is all documented here
 * [[Thalamus]] - information about the in vivo and ex vivo thalamus project
 * HippocampalLabeling - how to label the hippocampus in ex vivo
 * AmygdalaLabeling - cases being labeled by Dorit and Zeynep
 * MicroinfarctsProject - project helping Steve Greenberg's group scan microinfarcts
 * TumorProject - information on work we did with neurooncology group 
 * AndreHp - details on Andre's R21 for hippocampal labeling

=== Past ===
 * JeanWednesdayScans - documents scans conducted from 2008-2013 for Jean in bay 5 on Wednesdays
 * HistoPhoto - details about how to use Peter Sand's rig (no longer assembled)
 * InferringArchitectonics - details about labeling entorhinal and perirhinal areas
 * MtlProject - data processing steps used for the exvivo MTL projects
 * [[FindingMT]] - information on all in vivo and ex vivo MT projects
 * TracingMT - how to edit background in blockface images and digitized slides of MT
 * AllenInstituteProject - lifespan development project
 * GadoVsLfb - information on the project comparing gado and lfb as contrast agents in ex vivo hemipsheres

To Do:

 * for each ROI, description of location for scanning (i.e. MT is 2cm thick anterior to posterior)
 * add list of all ROIs to ExvivoDataCollection and goals
 * add Koen's new segmentation method directions to ExvivoRecons

General Info:

 . To save the header, do:

{{{
mri_probedicom --i 564000-000025-000001.dcm >> header_flash20_run1.txt
}}}
 . To look for the voltage used in the header, do:

{{{
mri_probedicom --i 564000-000025-000001.dcm | grep RFPULSE
}}}
and look at the value next to {{{RFPULSE[0].flAmplitude}}}. Or use Ctrl+s in emacs to search for RFPULSE.
