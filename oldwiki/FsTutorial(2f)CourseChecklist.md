#acl LcnGroup:read,write,delete,revert All:

<<TableOfContents>>

''See also:'' [[OrganizingFSCourse]]

= Course Checklist =
== Instructions for Mass Emails ==

1. Get the latest list of emails subscribed to the freesurfer mailing list by navigating to this link. be sure to do this in another browser otherwise you will be logged out of the FreeSurfer wiki: https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/interestlist.cgi <<BR>>
2. Create a text file of the comma-separated email addresses <<BR>>
3. Copy the text file here: /autofs/space/topaz_001/users/ah221/emails/. <<BR>>
4. Run this command on the text file: sed 's/,/ /g' name_of_your_recipients_file.txt > name_of_your_recipients_file_nocomma.txt <<BR>>
5. Edit the text file for the email you intend to send out. Check dates of the course, dates for payment and prices are all correct. <<BR>>
6. Edit mass_emails.sh for a test run first: <<BR>>
 a. Edit the recipients_test.txt file to have email addresses of course organizers you want to check the emails with. <<BR>> 
 b. Point the paths towards the correct recipients text file (recipients_test.txt) and the correct email content file. <<BR>> 
 c. Change the subject line of the email  <<BR>>
 d. Save your changes to mass_emails.sh  <<BR>>
7. Run mass_emails.sh script by running this command: ./mass_emails.sh <<BR>>
8. Wait to receive your email, check all the content and subject line is correct. <<BR>>
9. Edit mass_emails.sh to change the path of the recipients text file to be the most recent mailing list. Save your edits. <<BR>>
10. Source the mass_emails.sh script. <<BR>>

= E-mails =
== Before Registration Opens ==
=== Giving Course Mailing List Advanced Notice: ===

Subject: Upcoming !FreeSurfer Course

Hi everyone,<<BR>>
The next FreeSurfer Course will be held September 28th through October 1st, 2015 at the Martinos Center in Charlestown, Massachusetts. The schedule for this course has not been finalized but a tentative schedule can be found on the course website:

https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

Online registration for the course is currently scheduled to open on Tuesday, July 7th at 10:30am EST. At that time, the link to the registration page will appear on the website above. Any changes to this date or time, as well as notice that registration has officially opened, will be sent to this mailing list.

How to get a spot in the course:<<BR>>
 *Easy! Register on the day we open registration & submit an accepted form of payment by the deadline.

Some reasons why people are unable to attend the course: <<BR>>
 1. Waiting too long to register. The 50 seats in the course usually fill up within a day or two.
 1. Wanting to pay by credit card. Sorry, only cash and check are accepted.
 1. Waiting too long before requesting a check from their institution. (Make sure you
 put in the request for a check immediately *after* you register.)
 1. Not realizing cash payments must also be made by the deadline. (MoneyGram or Western Union transfers are accepted as well as personal deliveries.)
 1. Booking flights, sending in payment, and/or just showing up without registering for the course or moving up from the waiting list! 

For questions about the course, you'll likely find answers on the course
website:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

If you don't find what you're looking for, feel free to email me.

Allison Stevens<<BR>>
Lab Manager<<BR>>
FreeSurfer Development Team<<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging<<BR>>
Bldg. 149, 13th Street, CNY 2301<<BR>>
Charlestown, MA 02129


****To unsubscribe from this list, please click the following link:****<<BR>>
https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/unsubscribe.cgi


------------------------------
=== Reminder about Opening Registration ===

Subject: FreeSurfer Course Registration Opening soon!

Hello again,
A final reminder that registration for the course will open on Tuesday, July 7th at 10:30am EST. I will email this list again once it officially opens. The link to the register for the course will appear on our website at that time:
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

Please do not register before you have verified that you or your institution can meet the payment requirements (credit card is not accepted).


Later in the week, I will announce the course to the FreeSurfer mailing list, at which point any remaining spots in the course will likely be filled.


SOME INFO ON FUTURE COURSE OFFERINGS:
-We will most likely hold our Spring Boston course on April 4-7, 2016. We are waiting for our conference room reservations to be confirmed. For that reason the dates are tentative, however, these are the dates we plan to hold the course. 

-We will also very likely have a course in Europe in the Spring (April/May) and/or Summer (July/August). Whenever other locations and dates are confirmed, this mailing list will be notified. Please note that courses located outside of Boston are operated by a skeleton staff and may not offer all the same lectures & tutorials as our Boston course. We try to provide as much of the same material as we can but that depends largely on who and how many from our staff can attend.  


Allison Stevens <<BR>>
Lab Manager<<BR>>
FreeSurfer Development Team <<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging<<BR>>
Bldg. 149, 13th Street, CNY 2301<<BR>>
Charlestown, MA 02129

****To unsubscribe from this list, please click the following link:****
https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/unsubscribe.cgi




------------------------------

=== Opening Registration ===

Subject: FreeSurfer Course Registration now open!

The Freesurfer group is offering a four-day Freesurfer Tutorial and Workshop, September 28th to October 1st, 2015 at the Martinos Center in Charlestown, MA. You can find the link to the registration page at the top of our course website: <<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

Details about the content of the course, the location, registration fees, accepted payment types, and nearby hotels is currently on the website above. Please read the above page in its entirety before registering and before sending questions.

At the course, laptops are provided with FreeSurfer and practice data already installed. Attendees will work in pairs (sharing a laptop).

If you are not one of the first 50 to register, you will be put on a waiting list and will be notified if a spot becomes available. *Do not submit a payment or make travel arrangements until you have received an email confirmation that you successfully secured a seat in the course. 


Allison Stevens <<BR>>
Lab Manager<<BR>>
FreeSurfer Development Team <<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging<<BR>>
Bldg. 149, 13th Street, CNY 2301<<BR>>
Charlestown, MA 02129

****To unsubscribe from this list, please click the following link:****
https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/unsubscribe.cgi



------------------------------
== After Registration List is Full ==
=== To those who successfully registered (2 weeks before payment deadline): ===

Subject: Thanks for joining the September 2015 !FreeSurfer Course!

Hi everyone,
You are receiving this email because you registered for the September !FreeSurfer course. You are the lucky 50!

Here is some information to help you prepare for the course:

SCHEDULE<<BR>>
First, we are still in the process of finalizing the schedule, specifically the last day of the course. We are trying to fit in some new material as well as shift material around so the content flows well. For this reason, I still do not know what time the course will end on the last day (Thursday). I'm sorry - I realize some of you need this information to book flights. We hope to finalize this very soon. I can say the day will definitely not go past 5pm and probably it won't go past 2pm. If you must leave earlier to catch a flight, we certainly understand. Let me know if this is a problem for anyone. The schedule can be found here: https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Sept2015CourseSchedule

PAYMENT DEADLINE<<BR>>
Second, a reminder that the payment deadline is August 17th. Even if you are paying with an institutional check (which may take some time to be processed), we expect to be contacted by your financial institution by August 17th to confirm a check is being issued. These emails should be sent to Stacey (sladieu@martinos.org) and myself.

WAITING LIST<<BR>>
The course has a very long waiting list so if you cannot attend, please let me know as soon as possible so the next person on the waiting list has time to arrange travel.

MERCHANDISE
If you'd like to purchase some FreeSurfer merchandise, our store can be found here: https://freesurfer.threadless.com/


That's all for now! I'll check in with you all again soon!<<BR>>
Allison






------------------------------
== No Payment ==
=== If have not sent payment yet: ===

Subject: !FreeSurfer Course Payment

Hello everyone, <<BR>>
We have not yet received your payment for the upcoming Boston !FreeSurfer course.
The deadline for arranging payment is this Monday, September 13th. If we
do not receive your payment, your spot will be given to someone on the
waiting list.

If you have sent in your payment already or have made arrangements with   
Stacey, please let me know as you may have been placed on this list
accidentally. If I do not hear from you by the end of Monday, then I will
have to give away your spot.

Thanks, <<BR>>
Allison


-----------------------------------------------
=== To those who have not paid on payment deadline: ===

Subject: !FreeSurfer Course Payment not received

Hello, <<BR>> 
Yesterday was the payment deadline for the FreeSurfer course registration
fee. Our records show that we have not heard from you about arranging
payment for the course. If you have contacted us already, please let me know
of this error and I will modify your registration. In either case, if I do
not hear from you by the end of today, I will have to assume you no longer
want your spot in the course and will release it. If you have not contacted
us because you are still trying to work out the details with your
institution, that is fine but please let us know so we can keep your spot. <<BR>> 
Thanks, <<BR>> 
Allison

-----------------------------------------------
=== Cancelling registration due to not paying: ===

Subject: !FreeSurfer Course Registration Cancelled

Hello,
I am writing to inform you that your registration for the September 2015 !FreeSurfer course has been cancelled as we have not heard from you and have not received payment.<<BR>>
Allison

-----------------------------------------------
=== To person on waiting list being offered spot: ===

Subject: Open Spot in !FreeSurfer Course

A spot has opened up for the April Boston !FreeSurfer course. Please let me know  
by the end of the day whether you would like this spot. If I do not hear  
from you, I will offer the spot to the next person on the waiting list    
tomorrow morning.

Information about the course can be found here:
http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

Please be sure that you will be able to arrange payment for the
course by check or cash before you accept the spot.<<BR>>
Allison

---------------------------------------------------
=== To multiple people on waiting list being offered open spots: ===

Subject: Open Spot in !FreeSurfer Course

Several spots have opened up for the December FreeSurfer course. Please let
me know by the end of the day whether you would like this spot. Spots
will be given on a first come, first serve basis.

Information about the course can be found here:
http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

Please be sure that you will be able to arrange payment for the course by
check or cash before you accept the spot. <<BR>>
Thanks,<<BR>>
Allison


-----------------------
=== Enrolled into course from the wait list around the payment deadline ===

Hi , <<BR>>
A few people have given up their spots in the course so I enrolled you
from the wait list. The payment deadline is today but you get a 3 week
extension due to being enrolled so late. If you are no longer interested
in taking the course, please let me know as soon as possible.<<BR>>
Thanks, <<BR>>
Allison


Hi ,
Someone has given up their spot in the course and I was able to enroll you
from the waitlist. The payment deadline for those enrolled from the
waitlist is February 23rd. If you are no longer interested
in taking the course, please let me know as soon as possible.
Thanks,<<BR>>
Allison




-----------------------------------------------

=== To those on waiting list likely to get in after non-payers don't pay by cutoff date: ===

Subject: FS Course waiting list status

Hi there,<<BR>>
You are receiving this email because you are currently at the top of
the waitlist for the April FreeSurfer course in Boston.

I'm emailing to let you know that there are currently 9 people who    
enrolled in the course but have not yet paid their registration fee. They
have until Monday to submit payment. If we do not we receive their
payment, then I will open up their spot(s) to those on the waitlist. This 
means you have a pretty good chance of getting a spot in the course.

I am letting you know this to give you some time to verify whether or not
you can still attend the course. If you are no longer interested in
attending the course, please let me know so I can remove you from the wait
list.

Of course, I cannot guarantee that all 9 spots will open and that you will
all get into the course. However, given what I've seen happen in past
courses, I do expect there to be several spots that open next week and    
possibly a few more around 2/23 and 3/6 (the next round of payment 
deadlines). If you would accept a spot next week but not later in the
month, I'm happy to receive those specifics and note them in your
registration record so I don't continue to pester you.


Allison<<BR>>
p.s. Feel free to ask where you are on the waitlist if you are eager to
better understand your chances.



-----------------------------------------------
== Info on Course for Registrants ==
=== 2nd Email to Course registrants (after payment deadline passed & waitlisters have joined) ===

Subject: 

Hi everyone,<<BR>>

SCHEDULE<<BR>>
We are still in the process of finalizing the schedule, however, you can see
some of the updates that have been made at the link below:
https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Sept2017CourseSchedule
                        

E-MEET EACH OTHER<<BR>>
In the past, I’ve heard from course participants that they would have liked to get to know their fellow classmates better. In response to this, I make what I like to call the "course yearbook" - an Evernote notebook shared among course participants which contains information about that course's attendees. If you would like to participate in this, please send me:

-Your name<<BR>>
-A very brief statement about your background and research. Fun tidbits & trivia are welcome.<<BR>>
-Your picture or a picture from your life or research you are willing to share (This is optional but does make it easier for everyone to get to know each other. Please send a small jpeg file.)<<BR>>
-Your email address if you are willing to share it.

WAITING LIST<<BR>>
The course has a very long waiting list so if you cannot attend, please let me
know as soon as possible so the next person on the waiting list has time to
arrange travel.


Next week, we'll send out some learning material to help you prepare for the course.<<BR>>
Allison

-----------------------------------------------

=== Reminders and Tips: ===

Subject: 

Hi everyone,<<BR>>

LEARNING MATERIALS<<BR>>
I highly suggest reading the FreeSurfer paper in Neuroimage for a good overview of FreeSurfer's abilities and strengths:<<BR>>
http://www.sciencedirect.com/science/article/pii/S1053811912000389

You can find other suggestions to prepare for the course on here:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CoursePrep

COURSE YEARBOOK<<BR>>
Thanks to everyone who has provided information for the course yearbook so far. And
a reminder to all those who have not yet sent their information!

You can view the course yearbook here:<<BR>>
https://www.evernote.com/l/ACEcrxZecVVB_4cD0tC3bi7oGV9GjuhRJqs

Updates to the yearbook will appear at that link automatically. If you would like me
to post your information, please email the following to me:<<BR>>
-Your name<<BR>>
-A very brief statement about your background and research. Fun tidbits & trivia are
welcome.<<BR>>
-Your picture or a picture from your life or research you are willing to share (This
is optional but does make it easier for everyone to get to know each other. Please
send a small jpeg file.)<<BR>>
-Your email address if you are willing to share it.

A FEW TIPS/THINGS TO KNOW BEFOREHAND<<BR>>
Based on some questions we've received, it may be useful to know that you will be
provided with a laptop for the duration of the course. The laptop will allow you to
access lecture slides and work with FreeSurfer data. You will share the laptop with
one other course attendee so that you are working in pairs. Consider ahead of time
whether you would prefer to work with someone at the same experience level as you or
not. ID badges will be color-coded to show experience level.

Consider bringing:<<BR>>
-a notebook to take notes<<BR>>
-a thumb drive to save electronic notes from the course laptop<<BR>>
-an umbrella or raincoat because Boston weather is unpredictable

We will *not* be handing out paper copies of the slides in an effort to be
environmentally responsible. While viewing slides on the course laptop, you are
welcome to type up notes in the section under each slide, save it to the laptop's
desktop, and then transfer it off to a thumb drive. This is a great way to save
notes that correspond with each slide which can be easily shared with others. We're
also toying with a shared Google Doc idea that we'll bring up later...

ADDITIONAL MATERIALS<<BR>>
You can find additional resources on the following website which you'll use as a
reference throughout the course:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial


Allison & Emma, Course Organizers<<BR>>
FreeSurfer Development Team<<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging

----------------
=== Last email to attendees before course: ===

Subject: !FreeSurfer Course Announcement - Final Details

Hi everyone, <<BR>>
The FreeSurfer course you all signed up for is upon us. We’ll see you on Monday but just a few more details to get you prepared.

YEARBOOK
Thanks to everyone who sent in some info about themselves for the "class
yearbook". You can find that info at the link below. It’s not too late to
share! Just send it along to me and I’ll post it. The updates appear
automatically at the link below.
https://www.evernote.com/shard/s33/sh/53865206-4798-489f-97e8-b86e5c6fb1e8/7879fa97aeb69504601d28c1197c6cc3

COURSE SCHEDULE
The times on the schedule have remained the same however, some of the speakers have changed and slides have been updated:
http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Oct2014CourseSchedule

''Alternative:'' The times on the schedule have changed quite a bit since I last sent it to
you so please check them out. We have also updated our slides which can be
viewed by clicking on the name of each talk (if you want to get a head
start).


At the course, you will receive a paper copy of all the slides that you
can take notes on. Any last minute updates to the slides will be posted on
the wiki either during the course or right after the course.


START TIME<<BR>>
The optional Linux Talk/Tutorial will start at 8:30am *sharp*.
Everyone else should arrive before 9:30am to check in at the registration desk.

(Note: The Linux tutorial is very basic and is meant for those with
absolutely no Linux experience. It is by no means an in depth tutorial and
it will not teach scripting. Likewise, the FreeSurfer Jargon talk is aimed
at beginners unfamiliar with terms such as surface, volumes, segmentation,
etc.)

Please do not enter the classroom while the Linux Tutorial is taking place
unless you plan to participate in it.

OPTIONAL TALKS<<BR>>
You'll notice from the schedule that there are several optional talks. These are all great talks! In general, I arrange the schedule in such a way that topics that may not interest some people are back-to-back (i.e. beginner topics, advanced topics, off topic topics, etc.) and can allow you a longer lunch or the chance to leave early.  

PARKING<<BR>>
If you need to park your car at the Martinos Center, please read the
information about Parking on this website:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription#Parking

DIRECTIONS<<BR>>
Directions to the course are also located here:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription#Directions

If you are without a car, information on public transportation and the free bus shuttle are on the above site. 

FOOD<<BR>>
Coffee and a continental breakfast will be served each morning. Coffee along with some light refreshments will be available in the afternoons. There are several nearby cafes and cafeterias. Maps & menus to these places will be available at the course. 

PERSONAL LAPTOPS & DATA<<BR>>
For the tutorials, we provide laptops with FreeSurfer already installed as well as a sample dataset. We ask students to pair up so there are two people per laptop. We *cannot* troubleshoot issues that occur when using FreeSurfer on your personal laptop for the tutorial sessions so we ask that you only use the laptops we provide for the tutorials.

If you have data you would like to show to us, you may try to do so during the tutorials or breaks but keep in mind that we may have to give priority to those working on the tutorial who may have questions. However, there should be plenty of time throughout the course to get to help with your data.

COURSE PREP<<BR>>
I highly suggest reading the FreeSurfer paper in Neuroimage for a good
overview of FreeSurfer's abilities and strengths:<<BR>>
http://www.sciencedirect.com/science/article/pii/S1053811912000389

You can find other suggestions to prepare for the course on here:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CoursePrep

SOCIAL NIGHT<<BR>>
On Monday, after we have finished the first day of the course, we encourage everyone to come out to Boston Beerworks (a restaurant & bar) to meet some of our staff and your fellow classmates. 

Finally, please note the deadline has passed to get a refund for
cancelling your registration. If you cannot make it to the course, please
let me know as soon as possible so we can give your spot to someone on the
waiting list.

For questions about getting to the airport, see our FAQ:

http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription#FAQ

If there are any other questions, please feel free to e-mail me.<<BR>>
Allison

--------------------------------------
=== No course receipts for those who still haven't paid (1 week before the course): ===
Subject: FreeSurfer course receipts

Hello,
I wanted to let you know that a receipt for the course may not be available during your attendance at the course as your payment is still in process or has not yet been received. A receipt will be given to you once payment is confirmed, either at the course or emailed to you at a later date.
Allison


---------------------------------------------
== Auditors ==

=== To auditors I might be able to accept ===

All auditor spots are initially reserved for individuals in our lab and their visitors or collaborators that need the training. If we still have open spots, I can open them to others but I won’t know this until a week or two before the course dates. 

If you are still interested in auditing, please contact me again closer to the course dates letting me know your institution and lab.

---------------------------------------------
=== To auditors as soon as they sign up: ===

Subject: Auditing the !FreeSurfer Course


Hi,
I have signed you up as an auditor for the upcoming Boston !FreeSurfer course.
Information about the course can be found here:
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

As we get closer to the date of the course, I will send out emails about
ways to prepare for the course, parking, and other administrative details.

If for any reason you cannot attend the course or plan to attend
only a few lectures, let me know so I'm aware of how much room there is 
for other auditors.

Also, please note that auditors cannot participate in the tutorial part of the course.

If you have any questions, please let me know.<<BR>>
Allison Stevens <<BR>>
Lab Manager<<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging<<BR>>
Bldg. 149, 13th Street, CNY 2248<<BR>>
Charlestown, MA 02129

=== To auditors (1 week before the course): ===

Subject: Auditing the !FreeSurfer Course

Hi, <<BR>>
I have signed you up as an auditor for next week's FreeSurfer course.
Information about the course & its location can be found here:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription

The schedule for the course is located here:<<BR>>
https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial


On the day of the course, you will find a row of chairs in the back of the
room where you can sit.  If you arrive on Monday morning, please check in at the
registration desk and let them know you're auditing.

Unfortunately, as an auditor, you cannot participate in any of the tutorials. If you have questions about installing FreeSurfer or
processing data, please send those to the FreeSurfer mailing list. One
exception is that the UNIX talk/tutorial can be attended by auditors. It is
a very basic tutorial for individuals who have never used FreeSurfer or UNIX
before. Scripting is not covered during this talk. Auditors with no UNIX
experience may find this helpful.

If for any reason you cannot attend the course or plan to attend only a few
lectures, let me know so I'm aware of how much room there is for other
auditors.

If you have any questions, please let me know.<<BR>>
Allison Stevens <<BR>>
Lab Manager<<BR>>
Laboratory for Computational Neuroimaging<<BR>>
Massachusetts General Hospital<<BR>>
Athinoula A. Martinos Center for Biomedical Imaging<<BR>>
Bldg. 149, 13th Street, CNY 2248<<BR>>
Charlestown, MA 02129



-----------------------
== LCN emails about course ==
=== Ask for lab associated auditors: ===
Hi everyone,
We have an upcoming FreeSurfer course on May 5th-7th. If you have a student/collaborator/friend/soul mate you would
like to have attend as an auditor, please let me know their name and email
so I can put them on the list.

LCN staff are welcome to attend any lectures they like and don't need to
sign up as an auditor unless you plan to attend the majority of the
course (in that case, I just want to make sure there will always be a
seat available for you).
Allison

=== Announce course to lab: ===
Hi everyone,<<BR>>
Next week (Mon-Wed, 4th-6th), we'll be hosting another FreeSurfer course over in Building 114!

You can find the schedule and topics for the course here:<<BR>>
http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial

Feel free to attend any talks that interest you. The chairs in the back
are for the auditors but I'll have chairs along the left side of the room
for staff.

On Monday night, at 6:15pm we invite those taking the course to come out to Boston BeerWorks and meet the FreeSurfer staff and lab. Please join us!

Allison<<BR>>


---------------------------------------------------
=== Course Schedule : ===
Hi everyone, You can find the most up to date course schedule here:
https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/April2018CourseSchedule

**There have been many changes so please double check your talk times.**

If there are any issues with the times (mistakes I've made or times that won't work for you), please let me know as soon as possible
so we can switch it up before we print the schedule and send it out.

I depend on your kindness and dedication to make this course successful. Please volunteer for as many tutorials as you can so we can
make sure we have enough coverage:
https://docs.google.com/spreadsheets/d/1sBx3bnlwDFimfUPfuEDPyCMekuxdioMbP3fWyv2lmnw/edit?usp=sharing

On that same spreadsheet, you can put your name down if you're able to make it to the course dinner.

Thank you!
Allison

p.s. Remember to wear you FreeSurfer shirts during the course (laundry weekend!) and to read through/test out the tutorials you sign
up for to refresh your memory.


=== Course Slides ===
Hi again,
For the talks you are giving, please make sure to upload the most up-to-date version of your slides as soon as possible but
definitely no later than the time your talk is scheduled.

Information on how to do this can be found here:
https://surfer.nmr.mgh.harvard.edu/fswiki/FreesurferCourses#Slides

And please sign up for the tutorials after your talks. Many students will have questions specific to your lecture or questions that
you as the expert can answer best.

Allison



---------------------------------------------------
=== Reminders for staff: ===


A few other points about tutorials:<<BR>>
-Be sure to go through the tutorial(s) you signed up for before they happen to refresh your memory
about what happens in them (all the tutorials use freeview now)<<BR>>

-Please be proactive and walk around the room every now and then to see if people need help. Some
people are shy about raising their hands and "bothering us again".<<BR>>

-Please stay for the duration of the tutorial even if it seems like you're not needed. I swear,
every time someone leaves because it seems like things are under control, everything goes to hell.<<BR>>

-If you don't know an answer to a question, that is perfectly okay (we can't know all the answers).
Just point them to a person that probably knows (usually Doug or Bruce or whoever gave the lecture
related to the tutorial).<<BR>>

-If at any point, you can't make a tutorial, please let me know.


Friday before the course happens:<<BR>>
-The course is in Building 114 (room D1) and not this building.

-Conference Room C (just outside the main course room) will be the "backstage" staff room. It is reserved all day, for all 3 days. We'll have wireless internet set up so you can get work done while helping with the course if you it is more convenient for you to stay over there. There will also be snacks. 

-Wear your nametags! You can find them in the staff room (Conf Room C)

-In the course room, chairs on the left , against the windows, are for us. Chairs in the back are for auditors.

-Wear your FreeSurfer shirt(s)!

-Lecturers: When you get a question from the audience, be sure to repeat it into the microphone so everyone can hear it.

-Note that all lecturers should be there for the Q&A session on Wednesday at 5pm and all staff are needed to help pack up the laptops afterwards so that everyone can get to the dinner on time.




---------------------------------------------------
== Course is over ==
=== Email after course : ===
(**change link to schedule AND survey**)

Thanks very much to everyone for your participation in the FreeSurfer
course. I have just a few final announcements and then I promise you won't
have to hear from me again!

Some of you have asked where to find the link to the course evaluation. You
can find it at the very bottom of this page: <<BR>>
http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/Oct2010CourseSchedule

Or the direct link (which is rather long and might not be clickable) is: <<BR>>
https://spreadsheets.google.com/viewform?formkey=dHM0ZWFSY0owUVoyQmpMR3NTWUt
2SHc6MA

We do value your feedback and really try to improve each course after
hearing your suggestions.


Thanks so much! <<BR>>
Allison

'''Alternative version:'''

Hi everyone!

Evaluation
Thanks for taking the course! We would all appreciate it very much if you could fill out the course evaluation before you leave. Answer as much as you can & submit it, even if you can’t finish it while you are here. We start reading the feedback tonight while everything is fresh in our minds :).

The link to the evaluation is here:
https://docs.google.com/spreadsheet/viewform?formkey=dGZKM24xb1NpRDRJOHhwdmxCUm9CbFE6MA


Videos
You will find videos of all our lectures here:
http://www.youtube.com/channel/UCruQerP8aa-gYttXkAcyveA

The fMRI talks are not posted yet but will be soon. Check back in a week!


Freeview
The version of freeview that you were using during the course is our latest and greatest so it is not available with any of the FreeSurfer versions (5.3 or earlier) that we offer. However, you can download this beta version of Freeview from our website to replace the older version of Freeview that came with the FreeSurfer package you installed. You will find it on this website under where it says “Freeview dev build”:
https://surfer.nmr.mgh.harvard.edu/fswiki/Download


Learning Materials
You can always come back to the course website to get access to the most updated slides and tutorials. We will never take it down but we will update it:
https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial


Questions
If you have any questions about how to use FreeSurfer, please subscribe to our mailing list and post the questions there:
http://mail.nmr.mgh.harvard.edu/mailman/listinfo/freesurfer

You will get a faster response if you post there vs. emailing us individually. Be sure to mention that you attended this course as this will give us some context for how much you already know about FreeSurfer.

Thanks for being such a fantastic audience!
Allison

=== Course Dinner Reimbursement ===

To: Shevon Butler sbutler4@partners.org

Subject: Fischl Sept 2017 Event form

Hi Shevon,<<BR>>
I’m attaching an approval request for Ms. Boemer  related to an after-event celebration dinner hosted for my lab. Below is the event announcement (it’s an educational course). Janice White is our administrative staff member who will put in for the reimbursement.

Please let me know if there is anything else I need to provide.<<BR>>
Thank you,<<BR>>
Allison

Form from previous dinner is here:<<BR>> {{attachment:Appendix_A_2_formFischlSept2017DinnerReimbursement.pdf}}


---------------------------------------------------
== Social Night ==
=== To Book Atrium ===
If you plan on hosting the course social in the 149 atrium, please be aware of these rules:
 * you may only serve beer/wine (no hard alcohol!)
 * you need security detail if the number of attendees for the social exceeds 50 people
 * you need to fill out and sign an event request and detail waiver to confirm your booking 

To:  Rebecca Coburn Bassi at rcoburnbassi@partners.org
Subject line: event request for <date>

Hi Rebecca,


My group (Laboratory for Computational Neuroimaging) is hoping to host a small social (~20 people, beer/wine served) for those attending our course next week in building 149. Ideally, we're thinking of serving food and drinks in the east atrium. I attached the event request form and waiver. Please let me know if you need any other information.

Thank you,
Emma

Form from previous event is here:<<BR>> {{attachment:FScourse_event.pdf}}
