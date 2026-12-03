#acl LcnGroup:read,write,delete,revert LillaZollei:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: 
https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Archived-Notes.aspx
----
<<BR>>
<<BR>>



= FS Stream Development =
Meetings are the 1st and 3rd Wednesday of every month at 10:30am in Psychiatry conference room 2260.

== Agenda ==
1. Possible meeting topics/themes

        a.      Existing Issues below
        a.      qdec/Freeview/longitudinal/etc. demos
        a.      Recon-all code walkthrough
        a.      DTI visualization tools
        a.      Discussion of Q&A from emails sent to Freesurfer list

2. Future !FreeSurfer Course Ideas 

        a.      If expand course, consider Larry Wald to cover MRI, Matti to cover MEG, Doug to do Functional
        a.      wmparc movie (David)
        a.      block diagram for edits
        a.      aparc+aseg on talairach
        a.      longitudinal analysis
        a.      local gyrification index
        a.      more info on fmri
        a.      From Nick about the tutorial data set: the problem with using these new recons (done with v4.2.0) is that the currently used set, which was done with v4.1.0, and used in the course (ie all the group study stuff), is that that set contains all the edits that sita did. i think it would be best to make our reference buckner40 used for the course based on v4.2.0 though, but i dont know how much effort is involved in transferring edits.}

                      
3. Existing issues

        a.          how to deal with lesions
        a.          differences in hippocampal volume between wmparc and aseg. Bruce says we should not put hipp. volume in wmparc
        a.          mris_anatomical_stats/ wm volume, gm volume, correct way to get it
        a.          recon-all -show_edits add flag to show which edits have been done (cp, wm, brainmask, aseg, others?)
        a.      Validate Freeview direction/cosine
        a.      choroid should be added to ventricle as a single stat that is offered.
        a.      Ribbon VTK issues
                       *Andre is going to talk to Krish about this
        a.      Areas where surface/aseg still has problems: 
                       *Check Sita's recons
        a.      Use surface borders to correct gray/white borders on final aseg
                       *Bruce is writing code for this. Doug suggests using the ribbon for this, once the ribbon issues are sorted out (Andre's 50% vs. new method)
        a.      Tutorials/education
                i.     Update recons for course data- use bad acquisition? (to display for users what they may expect)
                       *Sita has rerun the buckner40 and it is ready for examination prior to editing.
                i.     List of current failure modes
                       *Allison will ask users what errors they encounter most. Please add yours here. mri_watershed? Talairach failure detection?
                       *How to edit segmentation and topology fixer problem need to be added to tutorial.
                i.     Freesurfer build updates wiki with documentation from any help files; help files also need updating
                i.     Freesurfer videos
        a.      Freeview: What do we want it to do?
                       *Will not completely replace tkmedit/tksurfer. Doug and David were asked to give a list of features to Ruopeng that should be added.
                i.     Aseg editing tutorial?
                i.     Import glmfit information?
                i.     Coordinates wrong?
                i.     Import tkmedit key functions
                       *Allison gave Ruopeng list of preferred key functions.
        a.      Hires recon: hires surface deformation
                       *Bruce currently working on this. Question as to whether this can be done with aseg (-cm). 
        a.      Labels for topology fixed areas
        a.      Longitudinal stream
                       *Martin
        a.      WMPARC surface bug
        a.      Replacing "unknown" parcellation.
        a.      New WMPARC/DTI stream in progress. Results look good. How to get into stream when ready?
                       *Doug updated mri_glmfit to read spreadsheet files
        a.      General protocol for Freesurfer 'plugins' (like the WMPARC/DTI, WMSA, MEMPRAGE, etc).
        a.      Jenni's Notes and suggestions from Berlin (see Allison's printout)

4.      Future Development

        a.      New features?
                       *Doug's registration stuff, Anastasia's tractography, Lilla's cvs, and Bruce's new aseg
        a.      Version differences? (based on stream fixes?) Issue Tracker system?
        a.      Speed (GPU, ICE)
        a.      WMSA integration
        a.      MEMPRAGE/multispectral integration - ratio first/last echo, deformation after
        a.      Integration of DTI
                i.     Tractograpghy?
                i.     Dt_recon- group analysis procedures?
        a.      Vertex-based volume measures?
        a.      Surface calculator
        a.      Cerebellum labeling
        a.      eTIV application
5.      Gauging FS against other methods:
        a.      FSL subcortical shape methods?
        a.      FSL integration? Surfaces into MELODIC, etc.
        a.      Recent publications looking at new methods compared to Freesurfer (See refs pasted below):
  
6.      How can we get this work done? Any funds to apply for?


----
References:[[br]]
Klauschen F, Goldman A, Barra V, Meyer-Lindenberg A, Lundervold A.

Evaluation of automated brain MR image segmentation and volumetry methods.
Hum Brain Mapp. 2008 Jun 6. [Epub ahead of print]
PMID: 18537111 [PubMed - as supplied by publisher]

Pengas G, Pereira JM, Williams GB, Nestor PJ.

Comparative Reliability of Total Intracranial Volume Estimation Methods and
the Influence of Atrophy in a Longitudinal Semantic Dementia Cohort.
J Neuroimaging. 2008 May 19. [Epub ahead of print]
PMID: 18494772 [PubMed - as supplied by publisher]

Khan AR, Wang L, Beg MF.
FreeSurfer-initiated fully-automated subcortical brain segmentation in MRI
using Large Deformation Diffeomorphic Metric Mapping.
Neuroimage. 2008 Jul 1;41(3):735-46. Epub 2008 Mar 26.
PMID: 18455931 [PubMed - in process]

Tae WS, Kim SS, Lee KU, Nam EC, Kim KW.

Validation of hippocampal volumes measured using a manual method and two
automated methods (FreeSurfer and IBASPM) in chronic major depressive
disorder.
Neuroradiology. 2008 Jul;50(7):569-81. Epub 2008 Apr 15.
PMID: 18414838 [PubMed - in process]

McDonald CR, Hagler DJ Jr, Ahmadi ME, Tecoma E, Iragui V, Dale AM, Halgren
E.

Subcortical and cerebellar atrophy in mesial temporal lobe epilepsy revealed
by automatic segmentation.
Epilepsy Res. 2008 May;79(2-3):130-8. Epub 2008 Mar 21.
PMID: 18359198 [PubMed - in process]

Eskildsen SF, Ostergaard LR.

Quantitative comparison of two cortical surface extraction methods using MRI
phantoms.
Med Image Comput Comput Assist Interv Int Conf Med Image Comput Comput
Assist Interv. 2007;10(Pt 1):409-16.
PMID: 18051085 [PubMed - indexed for MEDLINE]

Tu Z, Toga AW.

Towards whole brain segmentation by a hybrid model.
Med Image Comput Comput Assist Interv Int Conf Med Image Comput Comput
Assist Interv. 2007;10(Pt 2):169-77.
PMID: 18044566 [PubMed - indexed for MEDLINE]

Du AT, Schuff N, Kramer JH, Rosen HJ, Gorno-Tempini ML, Rankin K, Miller BL,
Weiner MW.

Different regional patterns of cortical thinning in Alzheimer's disease and
frontotemporal deme
