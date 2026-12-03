#acl LcnGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup.''

== Please see our LCN SharePoint site for the most up to date information ==
[[https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/IRB-Info.aspx]]

This page outlines our major IRBs and helps provide guidance to whoever is managing them.

'''Current LCN IRB Manager- Bram Diamond''' 

''If you see information that should be added here or updated/removed, please do so accordingly. ''

<<TableOfContents>>

= IRB Cluster Space =
We have cluster space to help manage our irbs. Each protocol should have it's own directory, with relevant logs and files kept inside. The protocol should be under a unix group that has permissions restricted to the study staff involved. For instance, our VETSA protocol has a "vetsa" unix group associated and users must be in that unix group to access the information. This helps to secure and protect PHI. For more information on the unix groups and how they relate to irbs, please see [[https://surfer.nmr.mgh.harvard.edu/fswiki/LcnAdmin#IRB.2CUNIX.2CandWIKIgroups|here]]. <<BR>>

The cluster space is located here:

{{{
/cluster/exvivo/rock/4/users/IRBs
}}}
= Web Resources =
The main MGH IRB website can be found at [[http://navigator.partners.org/|ResearchNavigator]]. If you toggle over "Resources for Clinical Research", you will see a drop down that has guidelines and policies for the IRB. <<BR>>

For more detailed information and resources, you can visit the Research Navigator intranet. Click "Employee Login" and use your @mgh.harvard.edu email to sign in. You will be redirected to a page where you can put in your Partners user-name and password. Once you are logged in, you can hover over the different categories on the toolbar.

Here are a few of the most helpful paths:

== General FAQ/Overviews ==
{{{
Manage --> Manage IRB/ESCRO/IACUC/PIBC Approvals --> Human Subject Research Protocol Approval (IRB)
}}}
This page summarizes the major components of managing an IRB (Continuing Review, AMEs, etc.)

{{{
Resources --> FAQ
}}}
This page has general questions about various topics. You can filter the page to show things related to the IRB.

{{{
Apply --> Apply for IRB/ESCRO/IACUC/PIBC Approvals --> Human Subject Research Protocol Approval (IRB)
}}}
This page is an overview that is great for setting up a new study and obtaining IRB Approval.

== Compliance Policies ==
{{{
Resources --> Research Compliance
}}}
== QI Program ==
{{{
 Departments --> Partners Oversight Committee --> Human Resource Quality Improvement (QI)
}}}
The QI program provides tools to help researchers conduct responsible and safe research. The two links that are the most helpful are "Regulatory Binder" and "Study Management Tools."  The "Regulatory Binder" tab acts like a virtual binder, and gives you a template for starting your own study binder. The "Study Management Tools" contains regulatory documentation and templates that are useful.

Marlene Wenthworth is the regulatory/compliance contact at building 149 and a good resource if you have questions  mswentworth@partners.org

== HIPAA Wiki Page ==
We also have a wiki page with some useful information about HIPAA rules and regulations here:

{{{
https://surfer.nmr.mgh.harvard.edu/fswiki/HIPAA
}}}
----
= Insight =
All IRB protocols are maintained on https://insight.partners.org. Log into Insight with Partners user-name and password, and click on the "Humans" tab to see a list of all (human) protocols that you are currently managing. If you click on the title of a protocol, you will be brought to a page that lists all of the correspondences with the IRB since the study was approved (the tab is called "Protocol Details"). At the top of the page, you will see a drop down menu with a button next to it that says "Create New Process." This is how you will begin most of your actions on Insight. The two main processes are Amendments (AMEs) and Continuing Reviews (CRs).

'''AME:''' This is an amendment or change to the existing protocol. You create an AME when you want to edit your consent form, add funding, add study staff, etc. Any change to your study must be approved by the IRB, because they make sure that the changes are ethical to human subjects. Insight shows you a list of all the AMEs that were submitted over the course of a study (and it numbers them in chronological order). You can click on any of the pdfs and read about the amendment and also the IRB's response.

'''CR: '''The continuing review is an annual submission that updates the IRB on the progress of the study. You provide updated enrollment counts, account for deviations, and generally just give the IRB a progress report. On the main "Humans" page of Insight, you can see the expiration date of all the protocols we manage. Please try to submit the CR at least 45 days ahead of the expiration date. Once it has been submitted, the IRB must review the CR and pass it through a series of sign-offs/checkpoints before they approve it for another year. If the protocol expires before the IRB has approved the CR, then you are not allowed to conduct any more research under that protocol until it has been approved. This is why it's better to be early than late with CRs! Insight keeps a log of all CRs that were submitted over the course of a study. You can click on any of the pdfs and read about the CR and also the IRB's response.

If you click on the "Forms" tab (under Humans), you will see the main forms associated with the protocol. When you create a new protocol, Insight takes your answers to a survey and automatically attaches the relevant  (blank) forms for you. Then you just need to go fill them out. Usually, you will see some funding sources, and then a few other links to forms that are specific to the type of study (such as secondary use of research samples/data, excess materials, etc.).

The "Staff & Access" tab has a list of all study staff - that is, anyone who will be working with the data. All study staff need to be CITI certified (if you aren't sure what this is, please visit [[https://surfer.nmr.mgh.harvard.edu/fswiki/LcnNewMember#IRBTraining|here]]). Certifications expire every 3 years, so it is important that you check the protocols routinely and notify people who need to take the re-certification (refresher) course. If a study staff has an expired CITI certification, you will not be able to submit any AMEs or CRs until they are removed from the study, or have completed their re-certification. Please save the training completion reports here:

{{{
/cluster/exvivo/rock/4/users/IRBs/CITI_completion_reports
}}}
Certification dates should be automatically updated in Insight when someone completes the re-certification (refresher) course. If it does not, contact the CITI Support line - support [at] citiprogram.org.

The "Attachments" tab has all attachments for the study, such as consent forms, advertisements, protocols and other supplementary material. Every time you update one of these documents, you must attach a new version. This process is often called "versioning" a document. For more information on versioning, see the section for it below '''(coming soon).''' Versions are a helpful feature, because they allow you to look back in time at all of the previous forms of a document and see how it changed. It is a paper-trail feature that is built into Insight. Since these documents are kept on Insight, we don't typically also save them in the IRB cluster directories. You should always check Insight for the up-to-date version.

== General Tips ==
Sometimes you need to use Microsoft Word instead of LibreOffice to edit the consent form and protocol templates. The templates have to stay "locked" so the required text can't be deleted, but LibreOffice breaks that lock for some reason. It is often easier to edit IRB documents on your laptop (assuming it's not a Linux one) with Microsoft Office so you can avoid submitting something and then finding out a week later they won't accept it because the lock is broken.

= How To.... =
== Submit an AME (General) ==
 1. Go to the protocol you would like to ammend (click on "Humans" and then the protocol title)
 1. Click the drop down menu next to "Create new process" and select Amendment
 1. Follow the survey and answer the questions
 1. Save
 1. Go on to the next step/tab (whether that be attaching documents, adding study staff, or just submitting)

=== AME Tips ===
 * Before submitting an amendment to change the protocol, make sure all staff have their CITI certification updated, otherwise, the amendment cannot be submitted.
 * You can always save and come back to an AME. If you save the application, it will be moved to the "Work in Progress" tab. You can get to this by clicking Humans --> Work in Progress
 * If you are making changes to documents (like consent forms), make sure you change the version date when you re-upload them
 * When you submit the AME, it will show up under Humans --> Pending Applications until it is reviewed by the IRB. If you would like to see more details on who still needs to sign off, you can click on the "submission history" button next to the AME. Sometimes this is helpful, because if a PI needs to sign off and that is holding up the AME, you can send an email to remind them.
 * If the IRB sends an AME back to you with questions, the AME will be located in the "Pending Applications" tab. Click on Humans --> Pending Applications to get to the AME and fill out the response to reviewer

== Add/Remove Study Staff ==
The most common AME is to add or remove study staff. A person cannot have access to data associated with an IRB until they are listed as study staff on that IRB.

 1. Follow the general instructions for creating an AME, and answer "Yes" on the question about adding or removing study staff.
 1. After you have saved the application, navigate to the Staff and Access tab
 1. If you are removing someone, click the checkbox next to the name you wish to remove, then move to submit the AME
 1. If you are adding study staff, click the "add study staff" button at the bottom of the page
 1. You can search for someone by name, or by''' partners username'''. Sometimes it is helpful to ask the person for their username if there is more than one listing for that name.
 1. Select the name you wish to add to the protocol and click "add to selected results"
 1. You can either search for more people to add, or hit

== Add someone outside Partners as study staff ==
If  someone from outside Partners needs to be added as study staff to our  IRBs (because they're directly involved in research activities here), follow the same steps as above, except when you would normally search for a person's Partners username, instead click next. This will bring up a page that asks if you need to add a non-Partners study staff member. Click yes and fill in the form with the required information for that external person.

'''Tips'''

 * The form only takes US addresses and phone numbers. If you're adding someone who works outside the US, just put in our mailing address and phone number. ''(This is what the IRB told Allison M. to do in April 2017)''
 * If the person will be '''doing the research here on-site at MGH''', they will need to go through the process to become a non-employee. Ask Allison S. for the latest non-employee application form. Fill it out and send it to Carol Barnstead who will send it to MGH admins. After the form is sent to MGH, the person will need to do the following things:
  * __Background check__ - they'll receive an email from a         company "HireRight" with information to complete
  * __Occupational Health appointment __- they will contact external person to set one up. They review your vaccine records and might do         a TB test.
  * __Required Trainings__ -
   * CITI biomedical research training (if they haven't already done it at their institution. If they have, ask them to send you their completion certificates - both basic and refresher courses. not too long.
   * Internal trainings on [[https://surfer.nmr.mgh.harvard.edu/fswiki/HIPAA|HIPPA]],         Confidentiality, the sexual harassment policy... things like         that. It's nothing like the long CITI trainings.
 After all of that is complete, the person should get an MGH non-employee ID badge and will be able to conduct research.

 * If the person will '''only be working with data remotely''', they do not need to go through the non-employee process. Currently (as of May 2017) the IRB is suggesting a "reliance agreement" is drafted and signed for each of these cases.
  * Initially, they said the person's home institution had to fill out a form ceding IRB review to MGH. This didn't make sense because they didn't have IRBs at their institutions for the projects they were working on with us. However, I think the only reason they didn't pursue this ceding method was because they hadn't done an internal cede agreement before, not because they determined it didn't apply or make sense.
  * Linda Pachecho ( lpacheco@partners.org ) is the person from the IRB who told us this and said to contact Laura Kea ( lkea@partners.org ) or Maria Sundquist ( msundquist@partners.org ) for the reliance agreement.

== Submit a CR (General) ==
 1. First, it is helpful to open the CR of the year before and have that up as you fill out the new one
 1. Click on the "create new process" dropdown and select "continuing review"
 1. Pick the type of study from the list (use the old CR as reference)
 1. Fill out the survey, and pay special attention to the questions. A CR is annual, so things may have changed since the last report (such as project status)
 1. If you need to provide an updated sample count or enrollment total, you must check the log for that project. Go to the protocol folder on the cluster and locate the appropriate files

=== CR Tips ===
 * Make sure you have submitted any study staff AMEs or general AMEs prior to submitting a CR
 * You can save a CR application and come back to it. The CR application can be found under Humans --> Work in Progress
 * When you submit the CR, it will show up under Humans --> Pending Applications until it has been reviewed (same as an AME)
 * If the IRB sends an CR back to you with  questions, it will be located in the "Pending Applications" tab (same as an AME).
 * You can check for published papers and also email the lab to see if any recent findings should be included. You can search PubMed for publications to include
 * Any instance of CITI certification expirations while actively on a non-exempt protocol needs to be reported on the CR as a minor deviation.

=== Minor violations, adverse event, other events ===
Minor violation log needs to be submitted with every CR (by entering the info pertaining to that study) even if there hasn't been any violations during the past year. Adverse events and other events need to be reported to the PI immediately. In such events, necessary paperwork must be be submitted to the IRB within 5 business days but notify the PI and lab manager immediately about it so they help you with devising the corrective actions necessary so it doesn't happen again.

When to report a violation:

 * When an unexpected event happens before, during or after scan or if some thing minor like for e.g. subject/PI/RA who obtained consent forgot to sign or date the consent form, always check with the IRB if some kind of submission (adverse event or other event) needs to be done or simply filling the minor deviation log is enough.
 * Failure to comply with the human-subject protection continuing education requirements is considered noncompliance with Partners Human Research Committee (PHRC) policies and should be reported at continuing review as a minor protocol deviation/violation. In other words, anyone who let their CITI certification expire while they were actively on a non-exempt protocol needs to be reported on the CR.

=== Other tips ===
 1. Before submitting the Continuing Review (CR), make sure all staff have their CITI certification updated, otherwise, the CR cannot be submitted.
 1. You don't need to attach the enrollment report (even though it says it is required) because the CR has an enrollment report embedded within it.
 1. If you are changing the status of your study from "Active-Open to Enrollment" to "Active-Closed to Enrollment-- All research activities complete, data analysis only (data analysis being performed by or on behalf of Partners investigators)," you do not need to include the consent forms, screening letters, or any other documents regarding patient interaction and consent. You just need the protocol summary, detailed protocol, and tracking log of minor deviations.

== Adding a funding source ==
Also known as "linking a grant to an IRB". Here are the directions of what to do in Insight:

 1. Create an amendment
 1. Say 'yes' to the '''Sponsor/Funding''' question, "Is a Sponsor / Funding source being added?". Check the checkbox next to "Check to add a Sponsor / Funding source".
 1. Say 'no' to all other questions except "Does your study involve an intervention / interaction with human subjects?". For this interaction question, answer with whatever is appropriate. If the answer is 'yes', do not check any of the options under '''Data Forms Updates'''.
 1. Under "Briefly describe the proposed changes", write something to the effect of: "We would like to link this IRB protocol to Infoed # ......". Put whatever is appropriate under the '''Rationale''' box (i.e. it is a newly funded grant).
 1. Say 'no' to the remaining two questions if it is indeed true.
 1. Hit 'Save'.
 1. You will be taken to the Forms page. Do not remove any existing funding in this amendment (do that under a different amendment, if it's needed).
 1. Click on Add Sponsor/Funding. This will bring you to a new page where you can search for the grant. The easiest thing to do is enter the Infoed number and hit Search.
 1. When the grant you want to link appears, click the 'Add' button to the right of it.
 1. This will then take you to the '''Sponsor Funding''' page. It is prepopulated with information from the grant. If there is something wrong, only some of the fields can be edited.
 1. Before you can move on, you have to answer 3 questions.
  * You will most likely say 'yes' to "Has the project been awarded at the time of this submission?". If you have not received the NOGA yet, you could choose 'no' and in the 'Explain' box say something to the effect of "Funding is on hold until we link the grant with this IRB protocol. Once it has been linked, we will receive the funds."
  * You will most likely say 'no' to the Medicare Coverage question.
  * And answer whether this is the primary source of funding. If you chose 'yes' to this last question, most likely you want to choose 'not applicable' to whether the funding covers subject study-related drugs, devices, etc.
 1. Hit 'Save'.
 1. If you made the new funding source the "primary source of funding", you will need to edit the other funding sources listed on the Forms page (if there are any) to make sure they are not listed as the primary source of funding.  Choose 'No change' to any funding sources not being changed.
 1. Go to the 'Submission' tab. If there are errors in your application, they will be detailed here. Otherwise, you can hit 'Submit'.

== Add a financial disclosure to consent form ==
Because of Bruce and Nick's company, !CorticoMetrics, there can be conflicts of interest on some of the IRBs. This may take additional time and revisions for IRBs (with Bruce on them) to be approved. You may need to add a financial disclosure to the consent form explaining Bruce's potential financial benefit from the research being done if it is used for !CorticoMetrics products. If needed, add the following paragraph:

{{{
Dr. Fischl, an investigator on this study, is a
co-founder of a company called CorticoMetrics. The company is developing brain
imaging software that is similar to the software being used in this study, and
therefore the company may benefit from the results of this study. The
hospital’s conflict of interest policies are handled by the hospital’s owner,
Partners HealthCare. In accordance with these policies, Partners has determined
that Dr. Fischl’s financial interest in the company creates no significant risk
to the welfare of participants in this study or to the integrity of the
research. If you want more information about this, please contact the Partners
Office for Interactions with Industry at 857-282-2024.
}}}
either to the end of the section where subject compensation  is discussed, or to the end of the introductory section where funding of  the research is discussed. These are standard placements for such  statements. <<BR>>

== Request for expedited AME ==

When a protocol is near an expiration date (under 2 weeks) and it is impossible to submit a CR because the most recent AME is still under review, you should take the following steps:

 1. Verify where the submission process is stalled by clicking on that circle icon under the Submission History column & making sure it's not simply waiting for the PI or one of us to sign off on it.

 1. If the submission is waiting on an IRB staff member, call (or email but the response rate to emails is lower) the administrator on the protocol (it is usually Georgia Washington) and let her know about the CR expiring soon and ask if the AME will get reviewed soon.  '''Don't start out by asking if she can make it go faster.''' Just explain the situation and ask her what she thinks will happen. From there, you can ask if it's possible for the AME to be expedited.<<BR>><<BR>>

 For Georgia Washington (but check the IRB administrator at the top of the Protocol Details page): <<BR>>
 Email: gwashington@partners.org <<BR>>
 Phone: 857-282-1906 <<BR>><<BR>>

 1. Make sure the CR is all ready to submit so as soon as the AME is approved, anyone can submit it.

'''Note:''' It is often the case that small AMEs (such as updating IRB approvals from outside institutions) can be under review during the submission of a new CR.  That said, if you are unfamiliar with the AME under review, you should contact the IRB administrator for guidance.

== Get a protocol summary ==

To get the protocol summary, you should generally look in two places:
 1. Check under the Attachments tab to see if there are any documents called "protocol" or "protocol summary."  These are usually addenda to or summaries of what was filled out on the IRB protocol application.
 1. Under the Forms tab there is a button that says "view full application."  This will be the complete protocol, including the changes from amendments submitted over time.

== Accommodate for the NIH "Just-in-Time" (JIT) initiative ==

It is now the NIH policy that grant applications require proof of an IRB protocol.  While a grant is still in the application processes, the Insight submission will not always include the precise fund number.  Use the following template when linking to a grant request:

This grant (<grant number>) requires proof of IRB approval in accordance with the "Just-in-Time" (JIT) initiative of the National Institutes of Health (NIH). Under JIT, the NIH now requests IRB documentation allowing <funding foundation> to complete the administrative review of the grant application. When the grant is funded, it will be formally linked to this IRB protocol with an InfoEd proposal number.

== Send protocol staff member AME/CR action link ==

When a protocol staff member has not signed-off on a an Insight AME or CR submission, it is helpful to send said staff member a direct link to the action required.  You can do this by first navigating to the pending application in question, clicking on the 'Submission History' button, going to the 'Detailed View' tab, and copying one of the links provided in the 'Comment' section.  Sending a staff member this link directly will expedite and simplify the application submission processes.

== Find the protocol associated with a scan project ==

Every so often, Karen Dervin will ask for a copy of the updated IRB approval letter for a list of scan projects.  Below is a list of scan projects that belong to us (taken from the "Scan accounts" Evernotes Notebook):   

||'''Account Name''' ||'''Project''' ||'''Applicable Bays''' ||'''Notes''' ||
||pmb ||exvivo development ||15T, 4.7T, bays 1, 2, 3, 4 5, 8 ||never-ending supply of hours ||
||p41 ||for p41 grant-related imaging (BA 32 or 25; scan to compare to synthesized scan; possibly rs-fMRI and DWI scans) ||14T, 15T, 4.7T, 9.4T, bays 2, 5, 8 ||1h left to spend before 6/1; On 6/1, recharges ($6K per year); ~75 h used as of 1/5/17; all spending must end by 5/31/19 ||
||wmf ||for invivo diffusion scans; will be used for Bruce/Doug/Andre/Jean’s segmentation preliminary data for upcoming gratin submission; use on phantoms to set up protocols & subjects ||bays 1, 3, 4, 6, 8 ||15h left to spend grant in NCE ending 3/31/17 ||
||fre ||Longitudinal grant; David Salat is doing scans in bay 7 using some of this time ||bays 6, 7 ||3.75h to spend by 3/31/17; On 4/1, recharges ($6K per year); all spending must end by 3/31/19 ||
||oct ||use on BAs 36, 20, 21, 22, 24, 25, 32, 41 & any surface scans ||15T, 4.7T, bays 3 & 5 ||62h left to spend before 7/1; On 7/1, recharges (80h a year); all spending must end by 6/30/2019 ||
||TBD ||BU CTE ex vivo scans || ||waiting to hear on NCE ||
||sur ||FS Maintenance grant ||bay 4 ||22.41 hrs to spend by 6/30?; On 7/1?, recharges (24h? a year); all spending must end by 6/30/2020 ||
||bec ||Brian’s funded EXC scans (currently McDonnell foundation); 10 subjects x 44h @ 3T and 21h @ 7T $159,250 total intended to scan 10 brains ||bays 3 & 5 ||337h; On ?, recharges (?); all spending must end by 8/31/2022 ||
||lat ||U01 LETBI scans ||in bays 3, 5, & 8 ||49h to spend by 1/1/18; 11h to spend by 1/1/17??; 18K budgeted for 2016 ||
||bed ||Brian’s development account; 30 subjects x 48h @ 3T and 24h @ 7T (2,160 hrs total; 432h expected per yr) ||bays 3, 5 & 8 ||0 h left; deal is not to use this account until total bec $ is spent ||
||dal ||Andre’s development account ||in all bays || ||

To find which protocol is associated with a scan project, either check the '''List of IRBs''' below, or go to the [[https://www.nmr.mgh.harvard.edu/facility/acct/tools.html|Martinos Account System Tools webpage]] and search protocols using the '''PROJECT CHECK''' feature.  After you know which projects are ours and which IRB protocol they are paired with, you can go onto Insight, download a copy of an updated IRB review letter, and send it to Karen.
----
= IRB Documents/QI Binders =
Every  IRB must have a study binder  which contains a complete history of IRB  submissions and  correspondence since the start of the study including:

 * all submissions,
 * review notification letters,
 * investigator responses
 * all versions of attached documents such as the Protocol, Protocol Summary, Consent Form, recruitment materials
 * any other correspondence between the investigator and the IRB.
 * subject-specific data (like signed consent forms, test results etc.)

The   study binders are typically in paper form (large 3-ring binders in a   locked filing cabinet), but they can also be maintained on a secure   cluster space. A second (or multiple) binder is used to hold patient   consent forms. During an audit, the auditor will ask to see the study   binder and the subject binder and will check to see if our lab is   following in compliance with the IRB. Partners has a virtual regulatory binder  called the QI binder which has digital "tabs" and templates that you can  print out to make your study binder. The QI  binder and resources can be found on Research Navigator, and the link is  listed under the "Web Resources" section of this wiki. The QI system  can help labs prepare for audits by helping them set up   organized study binders with good documentation. If you set up your   study binders with the recommended tabs/documents, it is much easier to   conduct safe, compliant research.

In the past, the QI regulatory binder was strictly paper-based, and any time a change was made on insight, you had to print out the AME or CR (or whatever it was) and add it to the study binder.  In 2015, Ani met with Marlene Wentworth ( MSWENTWORTH@partners.org ) who is a QI contact for the Martinos Center. Marlene said that as long as we had a record of our QI information somewhere online (either insight, or on secure cluster space), we could just put a note-to-file inside of our study binder with the location of the information. Subject consent forms, test results, and other subject-specific information needs to be kept in a separate, subject-specific binder (paper-based), but most of our other documents could exist as digital copies on the cluster or insight.

Our cluster space is set up to mimic a digital QI binder, with all of the relevant "tabs" set up as directories. Inside the directories, there are files/data, or a note-to-file explaining where the data/files are located. As mentioned above, and paper-based subject records need to be kept in a study binder, but moving much of the QI binder to a digital space has greatly reduced our paper-waste. For more information about the QI binder, visit Research Navigator, or keep reading below about individual IRBs and how to manage their content.

If we acquire our own MRI data for a study, a spreadsheet mapping subject names and IDs should be kept in the "Logs" directory of the study.

*Make sure the IRB directory has proper group restrictions so that only those on the IRB can access it.

= List of IRBs =
Main Current IRBs of the lab include:
||<tablewidth="1323px" tablestyle="text-align:center">'''Protocol #<<BR>>''' ||'''Title<<BR>>''' ||'''PI<<BR>>''' ||'''Commonly referred to as<<BR>>''' ||'''Project Codes<<BR>>''' ||
||# 2003P001937 ||Neuroanatomic  Mapping Studies of Post-Mortem Human Brain Through High Field Strength  MRI ||Bruce Fischl ||exvivo irb, or PMB ||pmb, p41, oct ||
||# 2012P001754 ||Computer-aided Diagnosis of Epileptic Foci ||Bruce Fischl ||FCD || ||
||# 2010P002798 ||Epidemiology of Dementia in the Framingham Study ||Bruce Fischl ||FHS || ||
||#  2012P002090 ||Longitudinal  Neuroimaging and Cognitive Study of HIV-Infected Children ||Andre van der Kouwe ||HIV || ||
||#  2012P002376 ||Development  of Novel Magnetic Resonance Imaging Acquisition Software ||Andre van der Kouwe ||Seq ||dal, fcd ||
||#2014P002470 || ||Lilla Zollei ||Lilla's pilot IRB || ||
||#2014P001307 || ||Martin Reuter || || ||
||#2016P000445 || ||Mert Sabuncu ||Mert's IRB || ||
||# 2016P001754 ||!FreeSurfer Development, Maintenance and Hardening ||Doug Greve ||!FreeSurfer IRB, FS, FSM ||sur ||
||# 2017P000114 ||Speech and music selectivity in human auditory cortex ||Lilla Zollei ||Speech + music IRB, Nancy Kanwisher project IRB ||fob ||




== Neuroanatomic Mapping Studies of Post-Mortem Human Brain Through High Field Strength MRI, Protocol # 2003P001937, PI - Dr. Bruce Fischl ==
This IRB is also known internally in the lab as ex vivo IRB or pmb IRB. pmb is also the 3 letter scanner code. Please be sure to maintain the group permissions as '''pmb''' for all the files in this directory. This irb covers  our ex vivo brain scanning and allows us to share de-identified data with non-profit collaborators.

All ex vivo related documents (IRB, applications, approvals, study staff CVs, delegation log etc..) are saved here:

{{{
cd /cluster/exvivo/rock/4/users/IRBs/Exvivo
}}}
=== Contents ===
As mentioned previously, this directory is set up to mimic the sections of the QI binder.  subdirectories (or "tabs") will either contain files and data, or they  will contain a note-to-file that explains where the information is  located.

The '''historical/ '''directory contains old folders and files from the pervious organization structure. They are kept for historical purposes, but are not part of the QI binder.

'''Exvivo_datashare_details.xls''' is a spreadsheet that tracks whom we share data with. As far as we know, the IRB never asked so far for details as to whom we  share the data with. But it's good to keep track because the IRB rules  are ever changing and they might want to look at it if something changes  at some point. But even for our own purposes this'll be an important  document to update so we know where our data is going.

=== Subject Tracking and Enrollment ===
Just like an invivo study, the irb requires us to keep track of how many subjects we scan under our irb. For each CR, the irb asks for a cumulative total.  Just like invivo studies, a brain is enrolled only ONCE. Even if you scan a brain more than one time (or scan small blocks of the same hemi), you still only count the brain ONE TIME toward the total enrollment. It is important to keep track of which samples were scanned during which years, so that during the CR you can pick up where you left off in the previous year and add more brains to get the new total.

Our sample count log is located here:

{{{
/cluster/exvivo/rock/4/users/IRBs/Exvivo/Logs/Sample_count.xls
}}}
*'''Note''': when submitting amendments or CR, you are forced to choose the Excess Human Materials document as one to edit. It shows up blank because this form was submitted on paper before Insight existed. You do not need to fill out this form again. You can just delete it from the Forms page.

For the continuing review (CR) submission for this project, you need to use the 'Excess Human Material' form. All the tissue samples we have so far which include the tissue samples we are keeping or the samples (like FHS) which we send back after acquiring data on them need to be counted for CR. The samples which won't be counted towards the total are the ones which we didn't acquire any data on. Details of the samples counted towards the continuing review total are here. Please update this document after every CR submission and mark upto which sample the total was counted.

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/Exvivo/Logs/Sample_count.xls
}}}
When submitting the Continuing Review (CR), include all the samples (which meet the criteria mentioned above) '''up to the day of submission'''. A time saver tip is to start the application and fill out the details except for the sample count and save it (don't submit it). It'll be saved in 'Work in Progress' section of Insight. When it's time to submit the contiuing review, click on the project that's saved in the 'Work in Progress' section and fill in the remaining details and submit.

If someone outside the group needs access to the MRI data, add them as non-study staff before they can work on the data. If they need the demographic info as well, then it is essential for them to be added as study staff before any identifiable information can be shared with them.  Do not send demographic info to anyone if they're not on the study staff. You can check whether someone is on the study staff by logging into Insight (using your partners user ID) and by clicking on the project title. You'll see a tab named 'Staff and Access' which shows you the study staff list. If you share ex vivo data with someone (with Bruce's consent and in compliance with the above mentioned regulations), keep track of it in this spreadsheet.

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/Exvivo/Logs/Exvivo_datashare_details.xls
}}}
As far as we know, the IRB never asked so far for details as to whom we share the data with. But it's good to keep track because the IRB rules are ever changing and they might want to look at it if something changes at some point. But even for our own purposes this'll be an important document to update so we know where our data is going.

Documents needed for CR submission:

 1. Progress report
 1. Latest protocol

Audit preparation:

 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Minor violation log (only if there were any minor violations) is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.
 1. Make sure the exvivo datashare spreadsheet is up to date.
 1. Update the delegation log

== Computer-aided Diagnosis of Epileptic Foci, Protocol # 2012P001754, PI - Dr. Bruce Fischl ==
All the documents related to this IRB are saved here. Please make sure to set the group permissions for the documents saved in this directory to 'fcd'.

{{{
cd /cluster/exvivo/rock/4/users/IRBs/FCD
}}}
'Secondary use of Research samples and data' form needs to be filled out for CR. To complete the application, you'd need the total number of cases that were analyzed during the past year.

Documents needed for CR submission:

 1. IRB approval from CHB (if the one we have has expired or about to expire)
 1. Minor violation log (if applicable)

Audit preparation:

 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Minor violation log (only if there were any minor violations) is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.
 1. Update the delegation log.

== Epidemiology of Dementia in the Framingham Study, Protocol # 2010P002798, PI - Dr. Bruce Fischl ==
All the documents for this IRB are saved here. Please make sure to set the group permissions for the documents saved in this directory to 'fhs'.

{{{
cd /cluster/exvivo/rock/4/users/IRBs/FHS
}}}
'Secondary use of Research samples and data' form needs to be filled out for CR. To complete the application, you'd need the total number of cases that were analyzed during the past year.

Documents needed for CR submission:

 1. Latest consent forms from the FHS group that were approved with their IRB.
 1. Minor violation log (if applicable)

Audit preparation:

 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Minor violation log (only if there were any minor violations) is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.
 1. Update the delegation log.

== Longitudinal Neuroimaging and Cognitive Study of HIV-Infected Children, Protocol # 2012P002090, PI - Dr. Andre van der Kouwe ==
'Secondary use of Research samples and data' form needs to be filled out for CR. To complete the application, you'd need the total number of cases that were analyzed during the past year. You'll also need the latest consent forms from the South African Research team group that were approved with their IRB.

All the documents for this IRB are saved in the following directory. Please make sure to set the group permissions for the documents saved in this directory to 'pmb'.

{{{
cd /cluster/exvivo/rock/4/users/IRBs/Andre_HIV_2090
}}}
Documents needed for CR submission:

 1. Latest consent forms from the South African Research team group that were approved with their IRB.
 1. Study synopsis, Summary and detailed protocols.
 1. University of Capetown's IRB approval.
 1. minor violation log (if applicable)

Audit preparation:

 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Minor violation log (only if there were any minor violations) is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.
 1. Update the delegation log

== Development of Novel Magnetic Resonance Imaging Acquisition Software, Protocol # 2012P002376, PI - Dr. Andre van der Kouwe ==
'Human intervention/interaction' form needs to be filled out for the CR. All the regulations that were mentioned for VETSA (below) apply to this project as well.

All the documents for this IRB are saved in the following directory. Please make sure to set the group permissions for the documents saved in this directory to 'pmb'.

{{{
cd /cluster/exvivo/rock/4/users/IRBs/Andre_SEQ_2376
}}}
Enrollment log is here. Update this and the demographic spreadsheet whenever a new subject is scanned (not necessary if it's a rescan).

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/Andre_SEQ_2376/Logs/Enrollment_Log.xls /cluster/exvivo/rock/4/users/IRBs/Andre_SEQ_2376/Logs/SEQ_DEV_demographic_info.xls
}}}
Documents needed for CR submission:

 1. Latest consent form, summary and detailed protocols, enrollment report
 1. Recruitment materials
 1. Updated minor violation log (if applicable)
 1. MR Screening form
 1. Progress report

'''NOTE- '''this Continuing Review must be reviewed and approved at a full board meeting because it involves 7T in vivo scanning. These meetings only happen a few times a month, so you can't submit this CR last minute like you might for other ones.

Audit preparation:

 1. Make sure all the consent forms are filed along with the metal screener and other relevant forms. Put note to files as needed. This should preferably be done (if applicable) at the same time you are filing the consents in the study binder. But if for some reason that didn't happen, make sure it's ready by the time of the audit
 1. Check the delegation log and update it if necessary.
 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Enrollment report is updated.
 1. Minor violation log is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.

== FreeSurfer Development, Maintenance and Hardening, Protocol # 2016P001754, PI - Dr. Doug Greve ==
All of the documents for this IRB are saved in the following directory. Please make sure to set the group permissions for the documents saved in this directory to 'fsmaint'.

{{{
/cluster/exvivo/rock/4/users/IRBs/FS/
}}}
Enrollment log is here. Update this, the pre-screening log and the subject key spreadsheet whenever a new subject is scanned (not necessary if it's a rescan).

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/FS/Logs/Enrollment_Log.xls /cluster/exvivo/rock/4/users/IRBs/FS/Logs/Pre_screening_Log.doc /cluster/exvivo/rock/4/users/IRBs/FS/Logs/Subject_key.xlsx
}}}
Documents needed for CR submission:

 1. Latest consent form, summary protocol, and enrollment report
 1. Recruitment materials
 1. Updated minor violation and adverse event logs (if applicable)
 1. MR Screening form
 1. Latest grant progress report

Audit preparation:

 1. Make  sure all the consent forms are filed along with the metal screener and  other relevant forms. Put note to files as needed. This should  preferably be done (if applicable) at the same time you are filing the  consents in the study binder. But if for some reason that didn't happen,  make sure it's ready by the time of the audit.
 1. Check the delegation log and update it if necessary.
 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Enrollment report is updated.
 1. Minor violation log is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.

== Speech and music selectivity in human auditory cortex, Protocol # 2017P000114, PI - Dr. Lilla Zollei ==

This is a joint project with Nancy Kanwisher's lab at MIT. The subjects are initially recruited and consented at MIT. They come to MGH for a Connectome scan. Even though there is an MIT IRB for the project, we must have our own IRB to consent subjects for the Connectome scan. The MGH IRB also requires a copy of the MIT IRB approval letter.

All of the documents for this IRB are saved in the following directory. Please make sure to set the group permissions for the documents saved in this directory to 'lzmit'.

{{{
/cluster/exvivo/rock/4/users/IRBs/Kanwisher
}}}

Enrollment log is here. Update this, the pre-screening log and the subject key spreadsheet whenever a new subject is scanned (not necessary if it's a rescan).

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/Kanwisher/Logs/Enrollment_Log.xls /cluster/exvivo/rock/4/users/IRBs/Kanwisher/Logs/Pre_screening_Log.doc /cluster/exvivo/rock/4/users/IRBs/Kanwisher/Logs/Subject_key.xlsx
}}}

Documents needed for CR submission:
***details needed***


Audit preparation:
***details needed***

= Closed IRBs =
== The VETSA (Vietnam Era Twin Study of Aging) Longitudinal MRI Twin-Study of Aging, Protocol # 2003P001394, PI - Dr. Bruce Fischl ==
Also known internally as VETSA IRB, related documents are saved here.

{{{
cd /cluster/exvivo/rock/4/users/IRBs/CLOSED_IRBs/VETSA
}}}
Please make sure to set the group permissions for this directory to 'vetsa'.

'''This IRB is now CLOSED (as of 12/22/16). If anyone wants to work with any VETSA data in the future, the IRB would need to be reinstated, which may require submitting an entirely new IRB. The "Historic" section includes old information about procedures done during the Enrollment period.'''

=== Instructions for Closed Enrollment ===
When  filling out a CR for this IRB, refer to the application from the  previous year and any IRB changes (except study staff amendments) that  were made during the past year. Submit a protocol summary, detailed  protocol, and minor violation log with your application. If the CR calls  for an update on data analysis progress, you may have to contact those  involved and inquire about new updates/publications.

=== Historic Instructions ===
'''These  are notes from a previous RA who handled this IRB while it was active.  There is relevant information about recruitment and form locations that  may be useful in the future.'''

At the time of  CR submission, e-mail BU RAs for recruitment numbers. Once you get the  recruitment numbers from them, fill out the 'Intervention interaction'  form with all the relevant details. When filling the form, refer to the  CR application from previous year and any IRB changes (except study  staff amendments) that were made during the past year. Make sure to  submit the latest protocols (summary and detailed), enrollment report,  minor violation log, recruitment materials, consent form for reapproval  of the project. Also check with the BU RAs if new subjects have been  recruited. Some background info about this statement is, since this a  longitudinal study and we are bringing back the subjects who were  scanned for VETSA1, IRB wants us to submit the final version of  enrollment report of what was submitted during end of VETSA1. This is  because IRB considers the recruitment already done since the same  subjects are being scanned and the total enrollment number should be the  same or more than what was reported at the end of VETSA1. BU RAs  mentioned that they have some replacements for VETSA2 study so the  enrollment total is higher for VETSA2. As of 2012, IRB approved us to  recruit 500 subjects at partner's site. BU team doesn't think we'll  exceed this total but if you notice that we might, make sure to submit  an amendment to increase this number. If we exceed this total before you  get a chance to submit the amendment, include this in the minor  violation log and submit an amendment.

Minor violation log:

This  needs to be filled out every time there's a minor violation such as,  subject or PI signing on the wrong line, forgot to put the date, subject  wasn't given a copy of the consent etc.. Insight website has a list of  what constitutes minor violation and adverse event, but note that it's  not an all inclusive list. It's usually best to check with the IRB  coordinator if you're not sure how to categorize the event. The minor  violation log needs to be submitted with every CR.

{{{
/cluster/exvivo/rock/4/users/IRBs/VETSA/Minor_Deviation_Violation_Tracking_log.xls
}}}
But other unanticipated events and adverse  events need to be reported to the IRB within 5 business days. If such an  event happens, notify Dr.Bruce Fischl and Allison Stevens immediately  so they can help you decide what to do next and also suggest corrective  actions to avoid such events in future. Once this is done, submit an  event report to the IRB. Make sure that this whole process happens  within 5 business days. Save copies of your submissions and also IRB  approvals in the path mentioned above.

Enrollment log:

This  doesn't have to be submitted for CR but it's just something we maintain  if ever there's an audit. It has the details about the subjects scanned  so far and notes on whether there were any issues during scanning.

{{{
ooffice /cluster/exvivo/rock/4/users/IRBs/VETSA/VETSA2_Subject_Enrollment_Log.doc
}}}
Consent form, Summary and detailed protocol:

If  ever you are making any changes to the study, please check all these 3  documents (and other supporting documents as necessary) to see if  anything in those documents has to be changed to reflect the changes you  are trying to make in the study. For example, if you need to change the  study coordinator's name, you might have to change the protocol summary  and consent form since they were the only 2 documents with the previous  study coordinator's name.

Documents/items needed for CR submission:

 1. Latest consent form, summary and detailed protocols, enrollment report (from BU RAs)
 1. Recruitment materials
 1. Updated minor violation log
 1. MR Screening form
 1. Updated enrollment numbers from BU

'''About #5''':  In the past there has been some confusion about this number. These are  the numbers reported each year: 2010: 422 2011: 422 2012: 458 2013: 458

The  numbers above might not match how many subjects we scanned. The reason  is the number includes all subjects eligible for the study who have been  recruited. It could feasibly include subjects that were recruited but  not scanned yet. So, for example, in 2013 it must have included 141  subjects not scanned.

Audit preparation:

 1. Make  sure all the consent forms are filed along with the metal screener and  other relevant forms. Put note to files as needed. This should  preferably be done (if applicable) at the same time you are filing the  consents in the study binder. But if for some reason that didn't happen,  make sure it's ready by the time of the audit
 1. Check the delegation log and update it if necessary.
 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Enrollment report is updated.
 1. Minor violation log is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.

== Development of Novel Pulse Sequences for Magnetic Resonance Imaging, Protocol # 2004P001910, PI - Dr. Andre van der Kouwe ==
Status  of this project is now 'closed to enrollment, data analysis only'. No  recruitment can be done for this project or consent from this project  can be used anymore. But the CR still needs to be submitted every year  to enable data analysis. 'Human intervention interaction' form needs to  be filled out for the CR. All the regulations that were mentioned for  VETSA apply to this project as well.

All the  documents for this IRB are saved in the following directory. Please make  sure to set the group permissions for the documents saved in this  directory to 'pmb'.

{{{
cd /autofs/space/rock_004/users/IRBs/Andre_oldSEQ_1910_STUDY_CLOSED
}}}
Documents needed for CR submission:

 1. Latest consent form, summary and detailed protocols, enrollment report
 1. Recruitment materials
 1. Updated minor violation log (if applicable)
 1. MR Screening form
 1. Progress report

Audit preparation:

 1. Make  sure all the consent forms are filed along with the metal screener and  other relevant forms. Put note to files as needed. This should  preferably be done (if applicable) at the same time you are filing the  consents in the study binder. But if for some reason that didn't happen,  make sure it's ready by the time of the audit
 1. Check the delegation log and update it if necessary.
 1. Make sure you have dated CVs of the study staff on file. (expire after 2 years)
 1. CITI certification of the study staff is up to date. Remind people to renew their CITI certification if it has expired.
 1. Enrollment report is updated.
 1. Minor violation log is up to date.
 1. Make sure you have saved electronic copies of all these in the path mentioned above.

= Animal IRB (IACUC) =
If someone in the lab wants to work with animals, you must create an "Animal IRB" for each different species you will work with. Instead of going to the Institutional Review Board (IRB) like human studies, animal studies are reviewed by the Institutional Animal Care and Use Committee (IACUC). You still use Insight, but click on the Animals instead of Humans tab after logging in.

So far (May 2017) Anastasia has one to scan monkey brains and Bruce has one to scan dolphin brains. Protocols to work with living animals are probably much more involved. The current protocols are considered "tissue only" and have been deemed "exempt" (meaning they don't need to be reviewed annually with a Continuing Review). Currently, it is not possible to amend a tissue only protocol. The IACUC told us until this changes in Insight, they do not required revised flowcharts to be included in the record for a tissue protocol. It hasn't been confirmed yet if this applies to any other changes as well.

More information is available in Research Navigator, just like Human studies, as well as at the IACUC home page [[http://is.partners.org/aniweb/index.htm|here]].

----
= Tips for Communicating with the IRB =
(Version Date: June 2008)

 1. When the review letter from the Committee is unclear and you are not certain of what exactly is being asked of you, contact your protocol administrator and ask them to have the person who chaired the meeting call you. Seeking clarification before responding will avoid multiple "back and forths." This can be particularly helpful when the IRB has voted to defer action on the protocol pending additional information from the principal investigator.

 1. When responding to questions in the review letter about the protocol and/or to modifications to the protocol required by the IRB, ALWAYS provide a point-by-point response, repeating the reviewer’s question or required modification and providing the answer in a different type font. Please submit complete responses, making certain that all questions are addressed. In this way additional questions are less likely to follow. The following is an example of such a response:
  a. It is not clear why a skin biopsy is needed for this study, and whether a biopsy is optional or not. A skin biopsy is an important but not essential part of the study, which    examines the new XYZ laser for tattoo removal. Cosmetic outcome, as measured by "before and after" tattoo photographs as assessed by an independent observer is the primary study outcome. However, histological analysis of remaining ink is a secondary outcome that we hope to measure in subjects who are willing to have a skin biopsy, because this new technique may disperse pigment more effectively than earlier lasers. Biopsies obtained will be compared to data obtained in prior studies of the ABC laser where optional biopsies were included (protocol number 2004-00123). Only subjects with tattoos on areas where a biopsy scar would be tolerable - i.e. on the chest, leg or back, not neck face or distal upper extremities - are approached (exclusion criteria clarified: subject with facial, neck or distal upper extremity tattoos are not eligible). However, regardless of site, all subjects will be counseled about the possibility of a scar or cosmetic asymmetry that can be caused by a biopsy (these risks were already described in risks section of protocol and consent form and are unchanged). Those who agree to a skin biopsy will receive an additional $75, and the consent form has been modified to describe this payment (page 2 of highlighted form), and a place where subjects may indicate their decision to allow a biopsy or not (page 4 of highlighted form).

 1. When responding to consent form edits, simply state that all consent form edits were accepted. When applicable, add “with the following exceptions.” The following is an example of such a response:
  1. All consent form edits were accepted with the exception of the following:
   . a) Your description of the arterial tonometry did not accurately describe the very minor discomfort as now stated… b) Your edits to the risks overstate the risk of rash - only 1/1000 people develop this, as now stated....

 1. Always include a "version date" and page numbers on your documents for recordkeeping purposes. There is a space on the protocol summary and the consent form template to indicate the version date.

 1. When you submit proposed changes (amendments) to the protocol for review, always comment on how the proposed changes will alter the risks and/or benefits of the study. Are you clarifying where a study procedure is performed or how long it takes? Or are you changing the exclusion criteria because of a serious adverse event in a particular population? The investigator's assessment of the risks and benefits and how they have, or have not changed, is important to the reviewers.

 1. At continuing review update study documents to incorporate all amendments approved over the past year. We do not require submission of a new version of the protocol summary and/or detailed protocol with each minor to moderate amendment. For example, increasing enrollment to account for screen failures, minor clarifications of inclusion/exclusion criteria, or small changes to study procedures don't require a complete revision of the protocol documents.

 1. Indicate a contact person, in addition to yourself, to receive copies of IRB correspondence for each protocol. Continuing review reminders are sent to the PI and to the contact person(s).

 1. Submit materials electronically using the IRB Upload Tool or via email, and follow with the signed signature page of the PI by fax. This will allow speedier submissions.

 1. Always copy your assigned departmental protocol administrator on any email regarding a protocol and identify the study by protocol number, principal investigator, and/or protocol title. This ensures that a copy of the correspondence is placed in the IRB study file. See the website for current assigned administrators by department: http://healthcare.partners.org/phsirb/paassign.htm

 1. When you receive an out of office reply from your protocol administrator or others, contact one of the managers listed on our website or the main office number at 617-424-4100. We will connect you to the person providing coverage and will assist you if your concern requires immediate attention.

----
= From previous IRB wiki page (.../fswiki/IRB/) =
*needs to be incorporated into information above. Allison Moreau deleted the old IRB wiki page on 1/19/17.

== FCD Restrictions (as of IRB on 10/25/2012) ==
''see [[https://surfer.nmr.mgh.harvard.edu/fswiki/CmetFcdProject|CmetFcdProject]].  See fcd for list of people on '''IRB'''''

 * Subjects must be assigned a code to deidentify them

 * The  list of which codes correspond to which subjects must be stored in a  database with restricted access OR a spreadsheet that is password  protected

 * Data we are allowed to keep in our records (ABSOLUTELY NO NAMES):
  * medical record number
  * age
  * gender
  * date of MRI scan
  * date of birth
  * raw data of MRI scan
  * diagnosis
  * neuropathology results
  * clinical history
  * relevant clinical dates

 * Can only look at data collected between 01/2005 and 12/2017

 * Data must be stored in a directory that only has group permissions set to 'fcd'

 * Must run computer programs to strip identifying information from the dicom headers

 * Data from this study can not be uploaded to a website or server (or shared with anyone outside of MGH)

== FindingMT ==
''see [[https://surfer.nmr.mgh.harvard.edu/fswiki/FindingMT|FindingMT]] for more information about project. See [[https://surfer.nmr.mgh.harvard.edu/fswiki/ExvivoGroup|ExvivoGroup]] for list of people on '''IRB'''''

== MtlConnectivity ==
''See [[https://surfer.nmr.mgh.harvard.edu/fswiki/MtlConnectivity|MtlConnectivity]] for more information about projeof us ct.  See [[https://surfer.nmr.mgh.harvard.edu/fswiki/BirnGroup|BirnGroup]] for list of people on '''IRB'''''

== VETSA ==
''see JenniNotes/VETSA - not up to date at all.  See [[https://surfer.nmr.mgh.harvard.edu/fswiki/VetsaGroup|VetsaGroup]] for list of people on '''IRB''' ''
