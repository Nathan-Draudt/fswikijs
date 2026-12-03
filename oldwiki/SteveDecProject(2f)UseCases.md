#acl AdminGroup:read,write,delete,revert

[wiki:Self:SteveDecProject top]

== Use Case Analysis ==
A use case analysis merely addresses the most obvious of questions: who needs the software, and what are they going to do with it.  The basics of this were just introduced, and now this will be specified in greater detail, as the 'use cases' drive the design requirements and ultimately the test plan.

=== Actors (Users) ===
In UML terminology, the persons (or software agents) external to a software component are called the actors.

==== Researcher ====
The qdec tool is intended for use by a very narrowly defined 'actor', that of a brain researcher who is already highly trained in the Freesurfer processing stream, and highly knowledeable of the type of data it produces, particularly the cortical surface data (such as thickness).  The qdec tool is intended to save the researcher 'drudgery' time, that of creating files which can be programmatically made (the FSDG file and contrast vectors).  The researcher is still required to know what qdec is essentially doing underneath, so that he/she has some confidence in their hypothesis testing work (making use of qdec).

=== Scenarios (Use Cases) ===
These establish the framework for test cases.  They also bring out the vocabulary of the system.  This vocabulary is defined in the Terms section following these scenarios.

==== General Case ====
All use cases follow the same general flow:

 1. Researcher uses recon-all to create the cortical surface data for all the subjects under study. (This step is outside the scope of qdec).
 2. The researcher formulates some hypothesis about the data that they would like to test, for instance, subject age versus subject cortical thickness (again, this is outside the scope of the qdec).
 3. The researcher starts the qdec application, which opens a GUI window.
 4. The set of subjects is selected by some means, possibly by merely opening a file containing the data on the subjects under study, or possibly by a more complex database querying mechanism.
 5. Upon 'selection' of the subjects, the data available for each subject, confounds, and error types drive the creation of drop-down menus allowing the user to select which effects should be incorporated into their hypothesis model.
 6. Once the effects are selected, the user presses a 'Go' button, which initiates the following sequence of work (conducted by qdec):
  1. creates the FSGD file (containing the X and A matrices)
  2. formulates an appropriate mris_glm command-line, and launches that command-line
  3. upon successful completion of the mris_glm command, the contrast vectors are created, and a second mris_glm command-line is formulated, and launched.
  4. upon successful completion of the second mris_glm, a command-line for tksurfer is formulated and launched, allowing the user to see their hypothesis variables displayed on the cortical surface
 7. The researcher may repeat steps 4 to 6 based on a revised hypothesis.

The use cases to follow specify specific usage instances, most of which are unique, driving very specific qdec requirements.

==== Use Case #1: SFN2005 Rapid Prototype ====
(nick and doug)
This use case is special in that is specifies a qdec prototype developed very quickly for show at the Society of Neuroscience 2005 conference.  It assumes usage with a particular dataset, which has some pre-computed data on-hand.

Upon starting 'qdec', a splash-screen with the QDEC logo is displayed, along with menu items titled 'File' and 'Help'.  The user selects File->Open, and opens the subject data file called <something>.qdec.  This file is a text file where each line of the file contains data for one subject.  Qdec procedes to parse this file, putting each column of data (belonging to a subject) into a data structure.  The parse function figures out (using hard-coded methods, thus saving development time) which data is 'discrete', which is 'continuous' and which data to ignore.  Minimal error checking is performed.

Once the data structure is created (not visibile to the user), the following GUI widgets appear on the screen:

 Discrete Factor 1: drop-down menu allowing selection of 'none', or one of all the available discrete factors, as read-in from the text data file.

 Discrete Factor 2: drop-down menu allowing selection of 'none', or one of all the available discrete factors, as read-in from the text data file.

 Continuous Factor 1: drop-down menu allowing selection of 'none', or one of all the available continuous factors, as read-in from the text data file.

 Continuous Factor 2: drop-down menu allowing selection of 'none', or one of all the available continuous factors, as read-in from the text data file.

 Smoothness Level: drop-down menu allowing selection of 1 of 4 different values (corresponding to pre-computed data)

 Measure: drop-down menu selection of 'thickness', 'sulc' or 'curv'

 Hemi:  drop-down menu allowing selection of 'left' or 'right'

 Go:  A button, that when pressed, does the following, displaying its status output in the terminal window from where qdec was launced (all this stuff is behind-the-scenes processing):

  1. checks for proper parameter selection
  2. creates an fsdgf file
  3. creates a contrast matrices file
  4. creates a command-line for mris-glm and runs it
  5. launches (via a tcl script?) tksurfer to display the calculated output

==== Use Case #2: Stats file analysis ====
(bruce)
This case would be for some simple data exploration and QA.  Read the SUBJECTS_DIR env variable, and foreach subject read all the $SUBJECTS_DIR/$subject/stats/*.stats files to compile a table (note: the scripts aparcstats2table and asegstats2table loop thru a list of subjects and creates a text table/spreadsheet, but it would be nice to be able to run things with a different volume as well (i.e. not aseg.mgz), and the script plot_structure_stats does volume plotting).  Select from a pulldown menu to show scatter plots of the volumes of any of the structures. Putting the mouse on any of the points would tell you the subject name. Double clicking on it would bring up tkmedit with the segmentation overlay. Being able to specify other env variables (e.g. PATIENTS and CONTROLS) in order to plot different subsets in different colors would be nice.

Scatter plotting of volumes/thicknesses in order to do visual outlier detection: a scatter plot of all volumes of a single structure and something that tells you what subject a given datapoint corresponds to. Also, showing the 'nsubjects x nsubjects' matrix of dot products of thickness vectors, which is a pretty good way to see when things have gone wrong.

==== Use Case #3 ====

==== Use Case #4 ====
