#acl LcnGroup:read,write,delete,revert All:

#  Course data testing and preparation 
This wiki has details about testing and preparing the tutorial data and wikis for the course. Check ReleaseTestPlan wiki for FreeSurfer release testing details. Details of Buckner40 data can be found here Buckner40Adni60Testing, Buckner40Notes

All the tutorial wikis in the course page mentioned below need to be tested but following are the details as to whom to check with if you need to make any changes to the tutorial dataset or the wikis.

http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial

If there has been a new FreeSurfer version release between the past FreeSurfer course and the current course, some of the tutorial data might need to be rerun with the new version and the tutorial wikis in the course page need to be updated. Wikis which might need to be updated before the course (if there has been a new version release) are as follows. Please note that not all sections need to be updated but just the relevant ones which might change when run with a new version such as figures or stats files.

Check with Nick. These use the Buckner40:

 *FsTutorial/OutputData

 *FsTutorial/AnatomicalROI

 *FsTutorial/GroupAnalysis

 *FsTutorial/QdecGroupAnalysis

Check with Nick. This uses some Buckner40 data I think:

 *FsTutorial/TroubleshootingData (see note under Longitudinal tutorial)

check with Martin. These use OASIS data:

 *FsTutorial/LongitudinalTutorial

'''Note''': The troubleshooting section of this tutorial and the FsTutorial/TroubleshootingData tutorial are rarely rerun since we would lose the errors that exist in those datasets. However, we should consider rerunning them periodically when there are major changes to surfaces, asegs, and aparcs.

check with Doug:

 *FsTutorial/MultiModal
 *FsFastTutorialV5.1

check with Anastasia. These use the MIND dataset:

 *FsTutorial/Diffusion
 *FsTutorial/Tracula

The data that should be run with the new version is the Buckner 40 dataset which is here. Do not overwrite anything in this directory but ceate a separate directory preferably naming it after the version release number

{{{
cd /autofs/space/birn_045/users/BWH/buckner_data
}}}

Check whether the recon-all needs to be run from scratch or retain the previous edits

Once the data is run and the edits are made, run the following script to copy the necessary files from these subject IDs to the corresponding subject IDs files in the directory '''/autofs/space/birn_045/users/BWH/buckner_data/tutorial_subjs/'''. Before running the script, make sure -qcache has been run on the main dataset.

{{{
/autofs/space/birn_045/users/BWH/buckner_data/tutorial_subjs/group_analysis_tutorial/scripts/update_from_group_study.csh
}}}

tutorial_subjs data is used for the course and should also be used to test the tutorial wikis. Important thing to check while testing the tutorial wikis is that the output on your computer (after following the wiki instructions) matches the one displayed on the wiki. Otherwise this might lead to some confusion among the course participants.
The *_before and *_after datasets in the above directory are for error and edit demonstration purposes and they don't need to be run with the new version.

After copying the data, you'll need to regenerate the glm and qdec data following the steps mentioned in the tutorial wikis. But check with Nick and Doug first whether they need to be rerun or the tutorial wikis need to be changed

 *FsTutorial/GroupAnalysis

 *FsTutorial/QdecGroupAnalysis

Apart from this, the datasets '''good_output''' and '''bert''' which are in the tutorial_subjs directory mentioned above need to be rerun with every new FreeSurfer version release.
