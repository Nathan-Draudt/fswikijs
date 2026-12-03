#acl LcnGroup:read,write,delete,revert All:
= FreeSurfer Courses =
On this page, you can find all the links and materials used to organize our !FreeSurfer courses.

<<TableOfContents>>

== Useful Links ==
=== External Sites ===
 * CourseDescription is the main information source about the course for users.
 * Sign up for course mailing list is [[http://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/interest.cgi|here]].
 * FsTutorial is the webpage that students will use during the course to view slides and tutorials.
 * During the course, students can submit questions to be answered by staff [[http://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/questions.cgi|here]].

=== Internal Sites ===
==== Students ====
 * List of current registrants is [[https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/attendees.cgi|here]].
 * Course Mailing list [[https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/interestlist.cgi|here]].
 * Questions submitted during the course can be found [[https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/questionslist.cgi|here]]. We then post an answer to the question on the FsTutorial/QuestionAnswers wiki.

==== Organization ====
 * FsTutorial/CourseChecklist contains:
  * prepared emails that are sent out to course registrants and auditors
 * CourseAuditors lists the names and emails of course auditors and those who volunteered to bring laptops.
 * CoursePrep has some information for students to read to prepare for the course. Please add more!
 * Registration is opened at alternate times to make it fair for people [[http://www.timeanddate.com/worldclock/custom.html?continent=australasia|all over the world]] to get a spot. Best times are 10:30am (favors Asia over Australia) and 3:30pm (favors Australia over Asia).
 * Krish's notes on the course databases are [[https://surfer.nmr.mgh.harvard.edu/fswiki/FSCourseWebsite/Notes|here]].

==== Data and wiki testing for the course ====
 * FsTutorial/CourseDataTests has old details about what needs to be tested and prepped for the course. Is this page still needed?

Make sure have latest freeview:

{{{
which freeview.bin
ls -alF `which freeview.bin
}}}
==== Physical Setup ====
 * FsTutorial/CourseLaptopSetup has the most up to date information on setting up the laptops for the course.
 * [[https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Data_admin|FsTutorial/Data_admin]] has the most up to date information about updating tutorial data on course laptops.
 * FreesurferCourseAdminNotes has laptop requirements, the updated laptop inventory, configuration notes, and old info on how to set up laptops in course room.
 * FsTutorial/CourseSetup explains old info on how to set up the laptops in the course room.
  * Should take notes from FsTutorial/CourseChecklist that are relevant to this page.
 * CourseTestCommands lists all the commands from the tutorials that would need to be tested (likely outdated).
  * This page will surely be outdated fast as tutorials change. Instead it should reflect one of each '''type''' of command that all the tutorials use so every laptop can be quickly tested at this minimum level.
 * FsTutorial/PersonalLaptopSetup explains the set up for users who are bringing their own laptops to the course. However, it doesn't exist anymore

==== Stats ====
 * FsTutorial/CourseHistory lists past courses and seminars (including multimodal courses and WhynHows).
 * FsStats tells us how many licenses have been downloaded by year

==== Slides ====
To prepare for the course, you will need to put your slides on the wiki so students can view them during your lecture. Directions on how to do that are below. You may upload Powerpoint or PDFs. Please contact Allison if you need help with these steps. 


##commit them to CVS, and turn them into a PDF handout for the course book.

## 1. Make a PDF handout of your slides to go into the book distributed to the class, following these directions & tips:
##  * Do Print Preview in Grayscale
##   * Make sure there is no color on any of the pages & no large areas of all black (these won't print well)
##   * Make sure all text & images show up correctly (sometimes special characters in text boxes disappear or text shows up behind an image)
##   * Make sure no text is missing (if text was a color other than black, sometimes it disappears in grayscale mode)
##   * Sometimes special characters in text boxes disappear or text shows up behind an image instead of in front of it.
##  * In Word, go to the Handout Master and remove the page numbers & dates as well as any other headers or footers (this will interfere with the page numbers I need to insert for the book)
##  * Print to PDF after choosing to do a '''handout''' with '''6''' slides per page in '''grayscale'''.

 1. On the wiki, slides are located [[http://surfer.nmr.mgh.harvard.edu/anonftp/pub/docs|here]] or in the directory /cluster/pubftp/docs (which is accessible to fsdev group users). The http site is readable by the public, but not writeable. To "upload" your slides to the wiki, do this:

{{{
ssh pinto
cd /autofs/cluster/pubftp/docs
cp <path/to/myslides.ppt> .
chmod a+r <myslides.ppt>
exit
}}}
''(Alternatively, you can log into transfer instead of pinto and do the above.)''

2. Go to the current course schedule page and make sure the link there points to the correct version of your slides. If not, update the link.

Some important notes:
  * This should overwrite the older version of your slides (make sure to use the same name so it does). 
  * One exception to this is if you are doing a different version of someone else's slides and it has not yet been decided that your version will be what's used in the future. If multiple versions of the slides need to be available to the wiki, create a folder with the name of course where you will use them (i.e. BostonOct2014) and save them there.
  * If for some reason, you need to save your slides under a different name please be sure to delete the old slides before you're done.
  




##=== Future Course Ideas ===
##This is a bit old...but kept here so we don't forget these ideas:


## 1. wmparc movie (David)
##  1. aparc+aseg on talairach
## 1. local gyrification index
 

=== Past Courses ===
*for more details about past courses, see FsTutorial/CourseHistory

In the order they occurred:
 * FsTutorial/BarcelonaSept2017CourseSchedule
 * FsTutorial/April2017CourseSchedule
 * FsTutorial/Sept2016CourseSchedule
 * FsTutorial/ToursMay2016CourseSchedule
 * FsTutorial/MultiModal2016CourseSchedule
 * FsTutorial/April2016CourseSchedule
 * FsTutorial/Sept2015CourseSchedule
 * FsTutorial/MultiModal2015CourseSchedule
 * FsTutorial/BrazilMarch2015CourseSchedule
 * FsTutorial/Oct2014CourseSchedule
 * FsTutorial/JuneNC2014CourseSchedule
 * FsTutorial/May2014CourseSchedule
 * FsTutorial/Nov2013CourseSchedule
 * FsTutorial/June2013FslCourseSchedule
 * FsTutorial/May2013CourseSchedule
 * FsTutorial/MultiModal2013CourseSchedule
 * FsTutorial/Amsterdam2012CourseSchedule
 * FsTutorial/May2012FslCourseSchedule
 * FsTutorial/MultiModal2012CourseSchedule
 * FsTutorial/April2012CourseSchedule
 * FsTutorial/Dec2011CourseSchedule
 * FsTutorial/June2011FslCourseSchedule
 * FsTutorial/MultiModal2011CourseSchedule
 * FsTutorial/April2011CourseSchedule
 * FsTutorial/Brazil2011CourseSchedule
 * FsTutorial/Oct2010CourseSchedule
 * FsTutorial/StLouis2010CourseSchedule
 * FsTutorial/June2010FslCourseSchedule
 * FsTutorial/MultiModal2010CourseSchedule
 * FsTutorial/CapeTown2010CourseSchedule
 * FsTutorial/Feb2010CourseSchedule
 * FsTutorial/Sept2009CourseSchedule
 * FsTutorial/June2009FslCourseSchedule
 * FsTutorial/MultiModal2009CourseSchedule
 * FsTutorial/April2009CourseSchedule
 * FsTutorial/Brazil2009CourseSchedule
 * FsTutorial/Jan2009CourseSchedule
