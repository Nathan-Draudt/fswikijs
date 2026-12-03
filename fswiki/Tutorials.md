---
title: Tutorials
description: 
published: true
date: 2026-03-30T20:54:55.829Z
tags: 
editor: markdown
dateCreated: 2026-03-30T20:54:53.364Z
---

# Virtual FreeSurfer Course for Boston Veterans Administration Feb 17, 2026

This is a 4 hour shortened version of our [Full 2-Day Course](https://surfer.nmr.mgh.harvard.edu/fswiki/VirtualCourse).

## Schedule

-   Tuesday, Feb 17 - Introduction / Single Subject Analysis / Group Analysis

|     |     |     |     |
| --- | --- | --- | --- |
| 12:00 - 12:30 | [Introduction to Freesurfer](/fswiki/Tutorials?action=AttachFile&do=view&target=va2026.fs.intro.pptx "Introduction to Freesurfer") | talk | Doug Greve |
| 12:30 - 1:30 | [Analyzing the Individual Subject](/fswiki/Tutorials?action=AttachFile&do=view&target=va2026.fsrecon.pptx "Analyzing the Individual Subject") | talk | Doug Greve |
| 1:30 - 2:00 | [Freeview Demo](/fswiki/FsTutorial/FreeviewDemo) | demo | Doug Greve |
| 2:00 - 2:30 | [Tutorial: Individual Subject Output](/fswiki/FsTutorial/OutputData_freeview) | tutorial | Nate Draudt |
| 2:30 - 3:15 | [Group Analysis](/fswiki/Tutorials?action=AttachFile&do=view&target=va2026.GLM.pptx "Group Analysis") | talk | Doug Greve |
| 3:15 - 4:00 | [Tutorial: Group Analysis](/fswiki/FsTutorial/GroupAnalysisV6.0) ([FSGD Examples](/fswiki/FsgdExamples)) | tutorial | Nate Draudt |
| 4:00 - 4:30 | Self-paced Practice | tutorial | staff |
| 4:30 - 5:00 | Q&A | tutorial | staff |

[Setting up the VM.](https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify) This is already done for the course.

[Full 2-Day Course can be found here](https://surfer.nmr.mgh.harvard.edu/fswiki/VirtualCourse).

  
  
  
  
  
  

# FreeSurfer Tutorials

The FreeSurfer tutorials provided below are designed to give users an introduction to using FreeSurfer, as well as get you acquainted with the concepts needed to perform its various modes of analysis and processing of MRI data. The tutorials are designed to be followed along in a terminal window, where commands can be copy/pasted into the terminal window instead of typed.

In order to run any of the FreeSurfer tutorials, you must have a valid [FreeSurfer](/fswiki/DownloadAndInstall) installation on your machine, and a local copy of the [tutorial data](/fswiki/FsTutorial/Data). Be sure to set the **TUTORIAL\_DATA** environment variable properly as specified on the [tutorial data](/fswiki/FsTutorial/Data) page.

## WARNING: The hyperlinks in the tables below used to download slides will NOT WORK in Google Chrome. Please use a different browser to access these slides.

### version 7.0+

Basics:

-   [Introduction to FreeSurfer Output](/fswiki/FsTutorial/OutputData_freeview)
    

### version 6.0+

Basics:

-   [Introduction to FreeSurfer Output](/fswiki/FsTutorial/OutputData_freeviewV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fsrecon.sep2022.pptx), [video](https://www.youtube.com/watch?v=8Ict0Erh7_c))
    
-   [Practice Working with Data](/fswiki/FsTutorial/PracticeV6.0)
    
-   [Troubleshooting FreeSurfer Output](/fswiki/FsTutorial/TroubleshootingDataV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/freesurfer.troubleshooting.sep2022.ppt), [video](https://www.youtube.com/watch?v=gf0BC0xs0tM))
    
-   [Group Analysis](/fswiki/FsTutorial/GroupAnalysisV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/GLM.pptx), [video](https://www.youtube.com/watch?v=EJewud8obuo))
    
-   [Multiple Comparisons via command-line (Permutation)](/fswiki/FsTutorial/MultipleComparisonsV6.0Perm) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/GLM.pptx))
    
-   [Qdec Group Analysis via GUI](/fswiki/FsTutorial/QdecGroupAnalysisV6.0)
    
-   [ROI Analysis](/fswiki/FsTutorial/AnatomicalROIV6.0) ( [slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.roi.EB_wiki.pptx), [video](https://www.youtube.com/watch?v=n5QkCwZZPko))
    
-   [Multimodal Analysis](/fswiki/MultiModalTutorialV6.0) ([slides- Part 1](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.multimodal1_2018.pptx), [slides- Part 2](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.multimodal-integration.Part2.pptx), [video](https://www.youtube.com/watch?v=gRl6bYF06hg))
    

Specialized topics:

-   [Longitudinal Processing, Edits and Post-Processing](/fswiki/FsTutorial/LongitudinalTutorial) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.longitudinal.pptx), [video](https://www.youtube.com/watch?v=vxJODPBLd3M))
    
-   [Diffusion Analysis](/fswiki/FsTutorial/DiffusionV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/dmri,fs.ppt), [video](https://www.youtube.com/watch?v=BKjBdeWYllk))
    
-   [TRACULA](/fswiki/FsTutorial/Tracula) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/tracula,fs.ppt), [video](https://www.youtube.com/watch?v=LpdYbe4pJK0))
    
-   [FS-Fast - fMRI Analysis](/fswiki/FsFastTutorialV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fsfast.ppt))
    

Other:

-   [Multiple Comparisons via command-line](/fswiki/FsTutorial/MultipleComparisonsV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/multiplecomparisons.ppt), [video](https://www.youtube.com/watch?v=EJewud8obuo))
    

---

### version 5.1/5.3

Data for the 5.1/5.3 tutorials can be found on the bottom of the [tutorial data](/fswiki/FsTutorial/Data#FreeSurferTutorialDatasets5.1.2BAC8-5.3) page.

Basics:

-   [Introduction to FreeSurfer Output](/fswiki/FsTutorial/OutputData_freeviewV6.0) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fsrecon.ppt), [video](https://www.youtube.com/watch?v=8Ict0Erh7_c))
    
-   [Troubleshooting FreeSurfer Output](/fswiki/FsTutorial/TroubleshootingData) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/freesurfer.failure_modes.ppt), [video](https://www.youtube.com/watch?v=gf0BC0xs0tM))
    
-   [Group Analysis/ Multiple Comparisons via command-line](/fswiki/FsTutorial/GroupAnalysis) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/freesurfer.groupanalysis.ERL.ppt), [video](https://www.youtube.com/watch?v=EJewud8obuo))
    
-   [Qdec Group Analysis via GUI](/fswiki/FsTutorial/QdecGroupAnalysis_freeview)
    
-   [ROI Analysis](/fswiki/FsTutorial/AnatomicalROI) ( [slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.roi.ppt), [video](https://www.youtube.com/watch?v=n5QkCwZZPko))
    
-   [Multimodal Analysis](/fswiki/FsTutorial/MultiModal_freeview) ([slides- Part 1](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.multimodal-integration.Part1.ppt), [slides- Part 2](http://surfer.nmr.mgh.harvard.edu/pub/docs/fs.multimodal-integration.Part2.ppt), [video](https://www.youtube.com/watch?v=gRl6bYF06hg))
    

Specialized topics:

-   [Longitudinal Processing, Edits and Post-Processing](/fswiki/FsTutorial/LongitudinalTutorialV5) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/freesurfer.longitudinal.ppt), [video](https://www.youtube.com/watch?v=vxJODPBLd3M))
    
-   [Diffusion Analysis](/fswiki/FsTutorial/Diffusion) [Diffusion and DTI Integration](/fswiki/FsTutorial/Diffusion_DtiIntegration) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/dmri,fs.ppt), [video](https://www.youtube.com/watch?v=BKjBdeWYllk))
    
-   [TRACULA](/fswiki/FsTutorial/Tracula) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/tracula,fs.ppt), [video](https://www.youtube.com/watch?v=LpdYbe4pJK0))
    
-   [FS-Fast - fMRI Analysis](/fswiki/FsFastTutorial) ([slides](http://surfer.nmr.mgh.harvard.edu/pub/docs/fsfast.april2011.ppt))