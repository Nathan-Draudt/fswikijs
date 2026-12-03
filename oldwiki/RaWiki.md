#acl RaGroup
''This page is readable only by those in the RaGroup.''

RaWiki/NewEmployee<<BR>>
RaWiki/GeneralInfo<<BR>>
RaWiki/ResearchSpecifics<<BR>>
##InternationalEmployee

<<TableOfContents>>

= The Office =
== Important Phone Numbers ==
 * Security Desk x6-5400
 * Environmental Health and Safety, '''Martinos office''' - x6-0191 (first contact for chemical spills, hazardous waste removal)
 * Environmental Health and Safety, '''MGH main campus office''' - x4-8419 (call for seriously hazardous chemical spills, report fire hazards, chemical exposure, etc. Do not call for waste removal)
 * Buildings and Grounds - x6-5270  (fix broken fixtures, change light bulbs,  move furniture, install whiteboards etc.)
  * You can submit work orders online [[http://webmaint.partners.org/webmaint/portal.aspx|here]]. It requires your Partners password. Building issues such as loud vents or temperature issues do not require a fund number.
 * Environmental Services - x6-5490 or email CRIVERA3 at PARTNERS dot ORG (book conference rooms, housekeeping issues)
  * You can see conference room availability through your [[https://outlook.partners.org/owa/auth/logon.aspx?replaceCurrent=1&url=https://outlook.partners.org/owa/|Partners email]]. Click on Public Folders (bottom left once you're logged in). From there, click on the arrows that precede the following words: Partners > MGH > Research Affairs > Conference Room. You cannot book a room through the website, you can only see availability.
 * MGH Operator x6-2000
 * Fax machine - 617-726-7422
 * Parking - x4-6588
 * Polycom phone # in Chesler or Room 2695 - 617-724-8406
 * Cafeteria - 617-643-0688

== Our address ==
The Admin office where mail goes is 2301. Our full address, for directing mail or packages, is: <<BR>>Massachusetts General Hospital <<BR>>Athinoula A. Martinos Center for Biomedical Imaging <<BR>>Bldg. 149, 13th Street, CNY 2301 <<BR>>Charlestown, MA 02129

== Directions to our location to send to others ==
You can find directions to our location here: <<BR>> https://surfer.nmr.mgh.harvard.edu/fswiki/DirectionsCNY


= Computer Tips & Ettiquette =

'''Help! My computer is frozen''' or '''I need to move my machine elsewhere!'''<<BR>> If your machine is frozen:

 1. ssh to it from another machine, i.e. {{{ssh pinto}}}
 2. run 'ps aux' and kill the offending process, i.e. '{{{kill}}} process#'. The process number is the first set of numbers on that processes' line.
 3. If the above doesn't work, follow the directions below for what to do before turning off a computer and then run '{{{halt}}}' to reboot.

=== If you need to turn off a computer in the lab, please follow these procedures: ===

 1. Run 'top' in a terminal window to see if anyone is actively running any processes on it
 2. Run 'last' and 'w' to see who generally accesses that machine and the most recent dates they needed it
 3. Check the local disk space at /space/machinename/*/users to see who saves files there
 4. Email the above users to make sure it will not interrupt their work if you shut down the machine. 

=== If you need to move the location of a machine, please follow these procedures: ===

 1. Connect a laptop to the exact network port you intend to switch the machine to. Browse to http://www.martinos.org/IP and record the IP address it tells you.
 2. If the IP address at the current network port matches the IP address at the port it will move to, no reconfiguration is needed. If they do not match, help will need to put in a request to have Partners reconfigure the IP address *before* you shut it down and move it. This could take a day or two.
 3. Email help AT martinos dot org and tell them the machine you plan to move, the seat or office # it is currently at, the seat/office # it will be moved to, and the IP address you got in the previous step. At this point, they will put in the request to reconfigure the port if necessary. '''Note''': If the computer has more than one ethernet network controller in it (where the ethernet cable plugs into the machine), you must continue to use the same one that the ethernet cable is plugged into when the machine is moved.
 4. Do not move the machine until help says it is okay.
 5. Follow the procedures mentioned previously for determining who to alert that the machine will be switched off.


=== To Retire a Machine ===

 1. Contact all machine users to clear their data or copy it elsewhere. If a user has left the center and you need to delete their files but can't due to permissions, then you need to contact help who can delete it as root.
 2. Once data has been cleared, and the machine is ready to be shut off, email help to let them know it's being retired so that they can remove it from their billing inventory. 

=== Disposing Old Computers ===

The first thing to do when disposing of a computer is to '''REMOVE THE HARD DRIVES'''. This is generally easily achieved by opening the side of the desktop tower and disconnecting and sliding out the hard drive(s). 
 1. Once removed, contact the help desk (help@mgh.harvard.edu) with a description of the machine, model, S/N and MGH inventory tag (if present). It's always nice to offer the machine to help first before asking for it to be disposed of.
 2. If the equipment has an MGH inventory tag you must contact Partners Research Space Management Group (phone number 617-643-2197) to have it removed from their capital equipment inventory database.<<BR>>
Older computers have that only have an 'MGH RESEARCH INVENTORY' tag. <<BR>>

 {{attachment:ResearchTag.JPG}} <<BR>>

Newer computers that generally cost over $5k will have an 'MASSACHUSETTS GENERAL HOSPITAL' tag (inventory tag).<<BR>>

 {{attachment:InventoryTag.JPG}}<<BR>>

 3. '''IF YOU DON'T REMOVE THE HARD DRIVE''': If you are getting rid of computers with hard drives that you would like scrubbed, you can contact Partners I.S. to arrange for a pickup. Call them here: 617-726-5085 to open a ticket and arrange for pick-up

 4. '''IF YOU DON'T REMOVE THE HARD DRIVE''': If you are throwing away monitors, printers or any computers with hard drives that don't require data scrubbing, you can contact Environmental Services at 6-5490 to have them picked up or older computers (see above) can simply be tossed into the electronic disposal bin in the shipping area (ground level) of building 149 (after hard drives have been removed). Keyboards and mice can be disposed of in the regular trash.



=== Recycling Old Computers ===
Call the Partners IT service desk-  617-726-5085

 . Have this info ready: Contact Name Contact Phone Number Building Where Hardware Is Located Floor and Room Where Hardware Is Located Quantity and Description of Hardware (Example: 2 Computers, 1 Monitor)

=== So you got a new laptop... ===

Essentially, you'll want to do 7 things:
 1. Linux users: set up terminal access. On windows, you can use putty. On Macs, you can the Mac terminal with the alias seen in the next section.
 1. Set up x2go, nomachine (see [[https://surfer.nmr.mgh.harvard.edu/fswiki/LcnTechFAQ|here]] for nomachine set-up steps), and/or vnc to have GUI access to your desktop and to the MRI scanners.
 1. Set up emails so they go to a friendly email program on the laptop.
 1. Make sure your laptop is encrypted.
 1. Make sure you have a back-up scheme set up which backs up your data frequently.
 1. Use the PEAS system to get all the software you'll need from Partners without having to pay extra for it.

=== Additional Mac specific laptop information ===

'''Setting up an alias file'''

To create an .alias file for a !MacBook, there are three different files that are necessary to have in the home directory. The files and their contents are listed below. 
 *The .bash_profile file: 
{{{
#    ____________
#    bash profile
#
 
if [ -f ~/.bashrc ]; then
  source ~/.bashrc
fi
}}}

 *The .bashrc file:
{{{
#    ______
#    bashrc
#
 
# settings:
 
set -o noclobber
 
# set prompt:
export PS1="\[\e[35m\]\h\[\e[m\]|\[\e[36m\]\W\[\e[m\]: "
 
# color settings:
export CLICOLOR=1
 
# source aliases:
if [ -f ~/.bash_alias ]; then
    source ~/.bash_alias
fi
 
# git:
if [ -f ~/.git-completion.bash ]; then
  . ~/.git-completion.bash
fi
}}}

 *The .bash_alias file:
{{{
#    __________
#    bash alias
#
 
 
## -------  General  ------- ##
 
alias ..='cd ..'
alias  l='ls -l'
alias rm='rm -i'
alias sa='source ~/.bash_alias'
 
 
## ------- Remote Login ------- ##
 
alias door='ssh username@door.nmr.mgh.harvard.edu'
alias moshdoor='mosh username@door.nmr.mgh.harvard.edu'
alias setupx2go='ssh -f -N -q -L5022:yourcomputer:22 -l mf223 door.nmr.mgh.harvard.edu'
 
 
## ------- Freesurfer ------- ##
 
fssource()
{
  unset FREESURFER_HOME FSFAST_HOME FSF_OUTPUT_FORMAT MNI_DIR FSL_DIR
  export FREESURFER_HOME=$1
  source $FREESURFER_HOME/SetUpFreeSurfer.sh
}
 
alias fs6='fssource /Applications/freesurfer/stable6'
alias fsdev='fssource /Applications/freesurfer/dev'
alias fstest='fssource /Users/andrew/freesurfer/fstest'
}}}

'''Naming your computer'''
Each computer in the lab has a unique name that is used to keep track of it. When you get your new laptop, you'll need to select a name for it and follow these steps to name the computer. These steps will change the name of the computer in the terminal.
 1. Run the following commands: 
{{{
sudo scutil --set HostName <computername>
sudo scutil --set LocalHostName <computername>
sudo scutil --set ComputerName <computername>
dscacheutil -flushcache
}}}

 1.#2 Restart the computer 
 1. Use the label maker to create a label with the new computer name and place somewhere on the laptop 

== Using the Wiki ==
The wiki is a great place to document your work as you go and a great resource for learning. It can be frustrating to work with at times. Here are some tips:

 1. If you are going to a wiki page that is not viewable to the public, you must use https and then log in using your wiki username in order to view it.
 1. If you want to edit a a wiki page, you must use https and then log in using your wiki username in order to view it.
 1. If you are searching for content on the wiki, enter the search term in the box at the top right and then click "text". Choosing "title" or just hitting enter rarely finds you all the results.
 1. Sometimes it seems that you can get into an annoying cycle where you log in, click edit, and then it tells you that you are not logged in. This seems to happen if you are also logged into any website that uses your Martinos Center account. There are two ways around this. You could use a different browser for logging into the wiki. Or, you could clear your cache and try logging into the wiki again.
 1. If you want to edit the wiki, you can choose to edit text or edit GUI (you can only see both options when using Firefox, not Chrome). If you want to make a table, it is best to do this through the text editor.
 1. You can choose to subscribe to a page that way you are alerted whenever it is updated. On the same note, if you are updating a page and don't want an alert to go out, click the "Trivial change" box before saving your changes.

== FreeSurfer Course Information ==
Just about everything you need to know about the !FreeSurfer courses we host can be found [[https://surfer.nmr.mgh.harvard.edu/fswiki/FreesurferCourses|here]]. Links to all the pertinent course websites & directions on uploading slides to the wiki and checking them into CVS are located there.


= Martinos Center Basics =
== Map of CNY149 1st Floor ==
This map shows the location of entrances, shuttle stops, scanner bays, security and the cafeteria on the first floor. [[attachment:bldg149-first-floor.png]]

== Center emails ==
nmrhr@nmr goes to Donna, Alex, Krista, & Carol. <<BR>>
timekeeper@nmr goes to Alex, Krista, & Donna <<BR>>
coreinfo@nmr goes to Bill Shaw, , Mary Foley, Thomas Witzel, Sam Mehl, Matt Hibert, Judit Sore <<BR>>
partnering@nmr goes to Bill Shaw & Bruce Rosen

== Computer Resources ==
Topics include remote access, purchasing cluster storage space, purchasing hardware & software, mailing lists, web space, etc.  <<BR>> https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/index.php <<BR>> http://www.martinos.org/martinos/userInfo/computer/faq.php<<BR>> 
https://www.nmr.mgh.harvard.edu/intranet/computer/mailing-lists

If you have questions that you cannot find an answer to on one of the web pages, email help AT nmr.mgh.harvard.edu. If you need to physically go see one the Martinos IT Help Desk staff members, use this map to find them. [[attachment:help_desk_map.png]]

=== Sudo trick to join additional groups once maxed out ===
The martinos NFS limits the number of groups you can be in to 16, and if this limit is exceeded, your shell randomly excludes groups. In order to gain access to additional groups, you can do the following trick (after emailing help to set the group to sudo):

{{{
sudo -u $USER -g <groupname> $SHELL
}}}

=== Give a user permissions to a file that belongs to a group they aren't in ===

As an alternative to the above sudo trick, you can give a user permissions to a file/dir that you own but belongs to a group they aren't in by running:

{{{
# to add user perms:
setfacl -R -m u:<user>:<group> <dir>  # -R recursive for directories
setfacl -m u:<user>:<group> <file>    # for files

# to remove user perms:
setfacl -R -x u:<user>:<group> <dir>  # -R recursive for directories
setfacl -x u:<user>:<group> <file>    # for files

# to check user perms of a file/dir:
getfacl <path>
}}}

=== Finger trick to search for Martinos Center users ===
If you would like to look up the email or username of a Martinos Center employee, you can use the "finger" command in a terminal window. Type in "finger @pdc" followed by the person's name or username, and hit enter.

Example: finger @pdc jane


=== Email trick for avoiding typing out nmr.mgh.harvard.edu ===
Typing out "@nmr.mgh.harvard.edu" or "@mgh.harvard.edu" can get annoying! You can substitute the "@nmr.mgh.harvard.edu" or "@mgh.harvard.edu" with "@martinos.org" and it will still work!

=== License key for Diffusion Toolkit (DTK) ===

In order to access Diffusion Toolkit (dtk), you will need a TrackVis license key. To do this, you can need to sign up for TrackVis here (http://trackvis.org/download/). You will receive an email with the license key and a link to download the software. If you already have TrackVis installed, you can use this new license key to access dtk and ignore the download link. Otherwise, follow the instructions for installing TrackVis.

== Computational Clusters ==
To get access to the computational clusters, specifically launchpad, email help@nmr.mgh.harvard.edu and cc your supervisor when you ask for a launchpad account. Information on how the clusters work can be found in the two links below. ''' '''

https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/computation.php <<BR>> https://www.nmr.mgh.harvard.edu/martinos/itgroup/launchpad.html ''' '''

Also see the lab's evernote account for information on how to submit jobs to launchpad.


=== Remote Access ===
This section is under construction. In the meantime, refer to these links: https://martinos.org/intranet/computer/email (requires your nmr username   and password) https://rc.partners.org/it-services/remote-access https://rc.partners.org/kb/email https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/encryptPolicy.php https://martinos.org/intranet/computer/remote-access http://www.martinos.org/martinos/userInfo/computer/faq.php

According to Paul Raines:<<BR>> Remote users who are not in groups with Linux workstations located at the center can use the machines hydra and trabant for running NX to get a remote GUI.

http://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/remoteAccess.php#nx

Then you can ssh to tensor or launchpad to run CPU intensive jobs.  If you need to run something interactive you can use the 'qsub -I' method of obtaining a node to run your program:<<BR>> http://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/launchpad.php#interactive

== Publications/Posters ==
All papers published while working at the Martinos Center must acknowledge the P41 grant which pays for a lot of the resources at the Center. You can acknowledge it as "NIH (National Center for Research Resources) P41-EB015896". For MGH logos and a list of grants to acknowledge based on resources/systems you use, you can find that here: http://www.nmr.mgh.harvard.edu/martinos/userInfo/operations/miscOps.php

=== ADNI-related publications ===
All manuscripts using ADNI data must be reviewed and approved by the ADNI Data and Publications Committee prior to submission. The DPC will strive to have a response back to you within 10 working days after you submit your manuscript so as not to slow down your efforts. Any manuscript submissions or questions may be submitted to edrake@genetics.med.harvard.edu

In order to be in compliance with ADNI policies, you must include the language at the link below in the required sections (byline, title page, methods, acknowledgements) before submitting: http://adni.loni.usc.edu/wp-content/uploads/how_to_apply/ADNI_Manuscript_Citations.pdf

Let Lee know (ltirrell AT nmr...) of any new publications or exciting news so he can post it on the lab website.

*****ATTENTION!!!: If you have a strict page number limit like in a workshop publication, consider if you want to use ADNI data in the first place or leave at least one page free for the ADNI acknowledgements and author names.

=== Poster Printing ===
All info is here: <<BR>> https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/posterPrinting.php

Don't wait until last minute or there will be a long queue!

== Why & How Schedule ==
A lecture series that teaches the basics of a wide variety of topics: <<BR>> https://gate.nmr.mgh.harvard.edu/wiki/whynhow/index.php/Main_Page



== MRI Scanner Info ==
=== MRI Safety and Operations Training Manual ===

Here is a [[https://mcgovern.mit.edu/images/stories/mitmri_sopa.pdf|link]] to the Martinos Center MRI Safety and Operations Manual.

=== MRI schedules ===
(where we can sign up for time on the scanner):<<BR>> https://www.nmr.mgh.harvard.edu/facility/schedule/index.html

=== Time Slot Rules ===
Policy: Slots on large bore scanners (bays 1-8) must be cancelled at least 48 hours in advance otherwise your fund will be charged for the time regardless of you not using it. For small bore scanners, you must cancel the slot at least 24 hours in advance. (As of January 2018)

 * Any slot that is listed as 'OPEN' can be grabbed. If there is a time you would like for which no slot exists (for example, 6-7am), email mri-time to request the slot and they will add it to the schedule. (For bay 5, you can add these slots yourself with the 'Add' button.)

 * For all slots you take and are assigned, you must enter the names of the individuals who will be doing the scanning during that slot. To do this, click on the slot and then click "Edit Note". If you do not have names in the "Note" section then Mary or Larry can give the slot to someone else.

 * You can sign up to be notified when slots are released. Most often these are slots in the immediate future but you'll also see slots that are released far in advance: https://www.nmr.mgh.harvard.edu/facility/secure/schedule/notify.html   Under Bay 4, for example, you would select "Open" to receive these notifications.

 * Slots must be cancelled with enough notice or you will be charged for the slot.  A slot may be cancelled without enough notice and not be charged if you have a valid excuse like "last minute subject cancellation", "subject illness", "subject no-show", "subject discomfort". If the slot was assigned to a development account, there is no scan account that can be charged according to Karen Dervin (despite what Andre says); however, it is poor conduct to be careless about slots others in the Center may need and we may be reprimanded for being so careless.

 * Cancellations that are less than 24 hours in advanced must be emailed to mri-time. Be sure to open the slots as well. If you have a valid excuse, make sure to include it in the email so you don't get charged. While you don't have to do this, you could also email mri-scan about the cancellation so others are alerted to the open slot. This might be a good idea if it's a highly coveted slot/bay or close to a major conference deadline.

 * If you are cancelling with more than 24 hrs notice, just open the time on the schedule. No emails to anyone are required. (Go to the scanner schedule, click on scan slot, then click "unassign".)

 * If you are done with your slot early you must release the slot by emailing mri-time@nmr.mgh.harvard.edu and mri-scan@nmr.mgh.harvard.edu  . This allows other groups to use the slot if they need to.  You would  make the subject line say something like "Bay 4 free until 11am today"  and then in the email you would write "due to early finish" or any other  reason that you are finished early. Be sure to open the slots if it's more than one 2 hour block. You can  ask mri-time to help with that if it appears as one long block of time  on the schedule.

 * If you are billed for a slot & you shouldn't have been, email Mary and Larry (mri-time) reminding them of how the cancellation was done. They will contact Karen to fix it.

=== Green badge exam ===
Once you have had your yellow badge from the MRI safety training for 4 months, you can test to receive you green badge. To do so, review the material [[http://www.nmr.mgh.harvard.edu/martinos/userInfo/safety/training_manual_082305.pdf|found here]] and make sure you can do all the items on the green badge checklist (located on page 33-34 in the pdf). Once you feel ready, email mri-time@nmr.mgh.harvard.edu to set up a time for your green badge exam.

=== Current Scan Rates ===
'''''last updated 25 October 2017'''''

The industry rate for a scan is $1200. The current exvivo rate is $300 as of 10/1/2016 and the invivo rate is $620. 

Historical exvivo rates:
 * Up to 10/31/2010        $537
 * 11/1/2010-7/31/2013     $588
 * 8/1/2013-9/30/2015      $245
 * 10/1/2015-9/30/2016     $250

=== Retrieve Bourget scan data from before January 2015 ===

Paul Raines, 11/30/2017:  Bourget data on volumes prior to 308 (approximately January 2015) is no longer
on network disk.  The data is only on Cloud Bucket backups.  You can retrieve
that data yourself by following these steps:

First, ssh to either transfer or pinto.  Then run {{{ /usr/pubsw/bin/findsession }}} to find the PATH to where the data was (if you don't already know) such as
{{{
/space/archive/227/siemens/Avanto-25096-20090713-111457-265000
}}}
Run
{{{
sudo /usr/etc/fetchsession PATH
}}} where PATH is the PATH from findsession of the data you want to recover.  The recovery may take anywhere from 1-40 minutes depending on how much of the volumes catalog is already cached locally and how big the data is.  At the end of a successful run, the program will output the path to where it put the recovered data which will always be under '''/autofs/space/duplarchive/restore'''.

As we rotate to new volumes every couple of months, the oldest volume will be removed from network disk.  So within a year, 308 will be removed from network disk.  Then 309 and so on.  We aim to keep at least the past two years of data on network disk.


= Administrative Ordeals =
== Booking a conference room ==
 * Call Environmental Services - x6-5490 or email CRIVERA3 at PARTNERS dot ORG to book conference rooms
  * You can see conference room availability via Outlook if you use the Partners Outlook program (not the web-based app) to view your Partners email.You cannot book a room through the calendar, you can only see availability.
 * To book the Chesler Library, email Donna Crowe (donna [at] nmr ...).  This may be harder to book, so try to do it farther in advance. If Donna is away, Stacey Ladieu (sladieu [at] nmr ...) or Monica Langone (mlangone [at] nmr ...) can access the calendar to book it or check reservations.
 * To book the South Central conference room, use the scanner schedules:<<BR>>
https://www.nmr.mgh.harvard.edu/facility/schedule/index.html


Note about using the projector in room 4501: First, connect your laptop to the cord that is currently attached to the wall VGA cord that's on the lower right
hand side of the door in front of you. Second, walk to the projector and press the on button for a few seconds
until the projector comes on. Third, make sure that the resolution on the laptop is set by 1024 X 768.  If the
resolution is high on the laptop nothing will show on the projection screen. Contact Carlos Rivera if you need help.

== Using the Polycom ==
The polycom can be borrowed from Donna Crowe (it is located in the bottom drawer of the file cabinet where the supplies are kept). You need to email her (donna@nmr) to reserve it.

If only one person is calling in, you can use the number that shows up when calling into the polycom.

If multiple people need to call in, they can call:<<BR>> Toll-free dial-in number (U.S. and Canada):<<BR>> (877) 495-8204

International dial-in number:<<BR>> (617) 500-8978

They should enter the conference code 5476708820 to enter the conference call.

You need to enter the leader PIN to connect the conversation: 0049.

== Booking a Clinical Exam Room ==
Use Google Calendars to book clinical exam rooms 2231 and 2232:

 * exam2231@gmail.com or exam2232@gmail.com
 * ''password:'' ask Allison S. or Allison M.

2233 is not bookable; it's for neurology only.

*from email from Stacey Ladieu on 8/25/15- don't need to email her like this page says http://www.nmr.mgh.harvard.edu/martinos/userInfo/scheduling/index.php

== Submitting a Work Order to B&G ==
http://webmaint.partners.org/webmaint/portal.aspx <<BR>> It requires your Partners password. Building issues such as loud vents or temperature issues do not require a fund number.

== Mailing a Package ==
=== Mailing through FedEx ===
If you are mailing a box through FedEx, go to the mailing area and fill out a FedEx Express Package US Airbill. The two important number are the Sender's FedEx Account Number which is 0021-0583-7 and the "Your Internal Billing Reference" (section 2) which is the fund number you are using to mail the package. Fill out this form, remove the first page (sender's copy) and keep this form, then stick the form to the package and place in the package on the FedEx shelf to be mailed out. Also, fill out the sheet in the binder next to the package drop-off with your tracking number.

== Purchasing an item ==
In general, to purchase something, you need to submit a request to Janice White which details the vendor, product #, quantity you want, price, description (as it appears in the catalog or on the website), and the fund number that will be charged for the purchase. The vendor must be an MGH approved vendor. Janice sends the request to Accounts Payable who issues a purchase order to the vendor. With purchase orders, the vendor sends us the item and an invoice. The invoice gets paid 45 days from the date on the invoice via a check cut by Accounts Payable. If there is an item you need/want that is not sold by an approved vendor, there are two options. You can ask the vendor if they would like to become an MGH vendor. You will need to fill out a vendor justification form which illustrates what this vendor sells that you cannot possibly get from an existing MGH vendor. This form and a quote for the item will be sent to Accounts Payable by Janice. There is no guarantee that the vendor will be approved. If the vendor sells upholstered furniture, they must meet strict Boston fire code regulations to become a vendor.

The 2nd option is to use petty cash for the item. Speak with Allison about this possibility.

MGH no longer reimburses employees for these kinds of purchases (travel & conferences are an exception).

MGH approved vendors include: Staples, B&H Photo, & PC Connection for hardware, software, and office supplies. Creative Office Pavilion, Ergo Girls, & Joyce Interiors for furniture purchases.

=== Purchasing from Apple ===

In order to purchase a product from Apple, you must request a quote here (https://ecommerce.apple.com) with the username appleproposals@partners.org and password shorM5uQ. When purchasing a Mac, iPad, or display you MUST also purchase the asset tag and delivery service. When your cart is complete, click send proposal and fill in your name, phone number, and email address in the form. Do not remove the email address from the "Send copy of proposal to" field. If you have any questions regarding the quote, email Kevin Black (kblack@apple.com). After receiving a quote, send the pdf to the Martinos help desk for approval. Finally, email Janice the quote and response from the help desk. 

Educational pricing can be viewed at the Apple Educational online store  here: http://store.apple.com/us-hed.

When it asks you to enter your school, look for Partners Healthcare System  Inc.

You can use the Partners Education discount at the Apple store for personal purchases. All Apple computers used for business purposes must be enrolled in PEAS  and configured to comply with Partners Security & Privacy policies such as  encryption. If you use a personal device for business purposes, yes you  must be enrolled in PEAS. If you purchase a personal device for personal  use only, then you do not have to be enrolled. Essentially if you are  using your device to conduct any business, even just read your email, you  should be enrolled.

== Submitting a Reimbursement ==
To submit a reimbursement from Partners, log in to the Oracle Peoplesoft Portal https://peoplesoftportal.partners.org/public/ with your partners credentials

This should take you to your homepage where you will see tiles for different options available to you. There should be a tile titled "Expenses", if not you should email Monica Langone at mlangone@mgh.harvard.edu and explain that you would like this tile to be made available on your profile.

Once it is available to you, click on the "Expenses" tile and then on the "create/Modify" tile to create a new expense report.

Your employee ID should be filled in on the next page, if not fill in the number which is located above the barcode on your MGH ID badge and click add.

This takes you to a report form where you can fill out the fields in a way that is relevant to the expense which you are submitting for. In the Approver Field, search for Peter Hickey's reference: PLH17

Description: what you are getting reimbursed for<<BR>> Default location: click on magnifying glass <<BR>> Reference: can be blank I think

Click on Accounting Defaults and add the following:<<BR>> % 100<<BR>> GL Unit  1200<<BR>> Dept   000000<<BR>> Phys  leave blank<<BR>> Project  put fund # you are using<<BR>> leave the rest blank. 

Once you're confident with the Accounting Default values you've added, click on OK to return to the report.

If you're submitting different expenses on one report, click the "+" button to add another line item and repeat steps as above. Do not combine expenses onto a total amount anywhere on the form, the report will total them for you and Peter needs the expenses broken down into the individual payments. As a general rule, if you have separate receipts, you should have these as separate line items.

Click on "Save for later" in order for the upload receipt option to become available to you. Then use this to upload .pdf files or images of any receipts and proof of payments that you have related to this expense. Make sure the uploads are all complete before submitting to prevent delays in processing your refund. In addition, try to keep the receipts small in order to upload properly.

Tips: <<BR>>
-When using OANDA to show currency conversion, have to enter date after date of purchase to have the correct date show on the conversion document<<BR>>
-In Description for each item, say which page of attachment receipt will be on and if there was a conversion done for it and the page that proof is on<<BR>>
-Insert header to insert page numbers in pdf of receipts

=== Submitting a Reimbursement (non-employees) ===
All non-employee reimbursements do not go through !PeopleSoft. Instead please fill out the following form: [[attachment:Non-Employee Business Expense Form.pdf]]

== Egencia (Buying a flight) ==
Information on business travel can be found [[http://is.partners.org/finance/travelcentral.html|here]].

First you must create an Egencia account [[https://www.egencia.com/pub/agent.dll?qscr=newa&gpid=14B18A80EFAB&nojs=1&dchg=&zz=1365179188713|here]]. Once the account is created, you can then book a flight and pay by fund number, [[https://www.egencia.com/pub/agent.dll?qscr=logi&&zz=1156430977699&nojs=1&dchg=EX01C9B47105KX$31$3DBVJU$3Dx$30$35u$34$36u$37$34$33$34x$35$38$34u$35$38i$34xpd$30$35mx$30$39p$31$36$3B.|here]].


== Business Cards ==
Generally, these require a sundry fund to purchase.

Through Partners, the cost is $34.25 for 1,000 cards. The card will only contain the MGH and HMS logos (not the Martinos Center logo). Email the [[attachment:MGH_business_card_form.pdf|payment form]] to partnersformsmanagament@standardregister.com . The card will look like this: <<BR>> {{attachment:business_card_example.jpg||width="322",height="187"}}

Alternatively, if you buy through Harvard University, the cost is $35 for 300 cards with 2 colors. It is $45 for full color (if we wanted to use our own logo, we could email them a .tiff with the logo). Another option is gotprint.com or moo.com for printing smaller batches and using our own logo. The online options will require the use of petty cash.

== What trash goes where? ==
Need to recycle batteries? Printer Cartridges? Dispose of chemicals? <<BR>> You'll find information on how to do these things here:  <<BR>> http://intranet.massgeneral.org/ehs/ehs_wastestable.htm

== Leaving the Lab/Martinos Center ==
 * Notify Monica Langone of your end date and reason for leaving regardless of anyone else you have notified. She is the only one that can stop the payroll and she needs at least 2 weeks notice to do this.
 * In some cases, you must send Monica and/or Carol a letter of resignation with your last day stated in the letter. This required of postdocs and faculty but not for "non-professional staff" (i.e. RAs, engineers).
 * Partners requires a written description of "dispensation of all research materials" used during your time here, including the location of lab notebooks and computer files. This should be given to the PI and a copy given to the Lab Manager.
 * Document and update the documentation of all projects you worked on so others can continue or use your work.
 * If you will continue to work on any projects after your end date, you and your supervisor should discuss whether your user account should remain open. In order for a user account to remain open, you will need to become either a Bulfinch Temp (paid employee), Nonemployee (requires a working visa if not a U.S. Citizen), or request continued access as a remote collaborator, [[https://www.nmr.mgh.harvard.edu/intranet/computer/accounts/remote|here]]. Continued remote access can be provisioned for 6 months and is approved by Donna Crowe and Monical Langone.  You'll need to proactively request an extension after 6 months if more time is needed.
 * Email forwarding, if needed, can be set up [[https://mail.nmr.mgh.harvard.edu/cgi-bins/forward|here]]. If your user account & thus email is being terminated, those who email you at that address will receive an automatic message saying you do not work here anymore. For professional appointments, the auto-response message can be customized (ask help@nmr).
 * If you are using a lab-owned laptop, clean off your laptop (move needed work files to the network & delete your personal files) and have the encryption user/password reset. For TrueCrypt, help can do this. For Safeboot, Partners helpdesk must do it. Be sure to request help from the helpdesk at least one week before your last day. Submit a help desk ticket by calling 617-726-5085, or on https://helpdesk.partners.org.  You will need to backup your hard drive, delete any confidential partners business, and then the device can be decrypted.
 * Clean out your desk - anything left behind will be thrown out

<<BR>>On your last day:

 * give any keys and laptops you were using to the lab manager (along with encryption password)
 * turn in your ID badge to the lab manager or Monica Langone or Carol Barnstead
 * turn in lab notebooks & any other property belonging to the Hospital or Center to the PI or lab manager
 * You are reminded that any and all intellectual property created while employed at MGH becomes Hospital property: http://healthcare.partners.org/OGCpolicies/IPPolicy.pdf

<<BR>>Lab manager:

 * must alert Monica of end date; commonly takes 2 weeks to produce leave papers for weekly employees
 * for weekly employees, explain vacation cash out & benefits termination
 * remove person from lab mailing list
 * remove person from IRB protocols if no longer working on those projects
 * remove username from various unix groups
 * email employee to see if they are ready for their user account & email to be terminated.
 * if applicable, remove user from various wiki access groups

= Partners/MGH Basics =
== ID Badge ==
If you are having trouble with your ID badge (besides initial access which Donna Crowe requests), go to the Security desk at the west end of the building (near the cafeteria tables).

== Peoplesoft ==
Partners website to view your paycheck, sign up for health benefits and discount MBTA passes as well as anything else HR-related: https://peoplesoftportal.partners.org/login/login.asp?CTAuthMode=BASIC

== Partners Telephone/Email Directory ==
Search for Partners employees and update your own profile on this page: http://ppd.partners.org/scripts/phsweb.xwl?APP=PDPERS&ACTION=JUMPMAIN

To update your profile or sign up for MGH email lists, follow the directions [[http://hr.partners.org/mgh/broadcast-receiving-2.aspx|here]].

== MGH Intranet ==
http://intranet.massgeneral.org/intranet/

== Helpdesk ==
http://helpdeskselfservice.partners.org/

== Encryption & Registering Devices ==
You must encrypt your laptop, iPad, iPhone, and USB drives which access the Partners network/email and/or store patient health information or other private information. If you're checking your Martinos Center email from a device that isn't encrypted, you are violating this policy. Info on encryption is below: <<BR>>  http://helpdeskselfservice.partners.org/applications/encryption/encryptionfaqs.aspx

Register non-Mac laptops with the Martinos Center at the site below in order to be able to connect to the network:<<BR>> https://www.martinos.org/martinos/secure/changePass.php

Register Mac devices through the Partners enrollment system:<<BR>> http://www.martinos.org/peas

 * Partners requires all institutionally owned or issued Macintosh devices (devices purchased with corporate or hospital funds, including research grants, and donated equipment) enroll in the Partners Enterprise Apple Support (PEAS) program. Partners also requires that personally owned Macintosh laptops, used as the primary device for accessing Partners systems or data (including email), validate compliance with IS Policies, Standards and Procedures such as encryption. Currently, there is only one acceptable method of validation: PEAS. Through PEAS, Partners collects system information relative to compliance, security, and support. No personal data is captured.

'''Note:''' When enrolling your Macintosh devices in PEAS, please use the enrollment package at http://www.martinos.org/peas instead of the generic Partners enrollment tool. If you have a device already enrolled in PEAS you can download & run the package at http://www.martinos.org/peas in order to join it to the Martinos Center PEAS group.

== Ellucid (MGH Policies) ==
View all MGH policies and procedures here: https://hospitalpolicies.ellucid.com

This replaced the old system (Trove) in March 2015.

== IRB/INSIGHT ==
To check IRB protocols or grant funding:  <<BR>> https://insight.partners.org/login/login.asp?CTAuthMode=BASIC <<BR>> http://healthcare.partners.org/phsirb/

=== IRB Tips & Info ===
https://surfer.nmr.mgh.harvard.edu/fswiki/IRBguidelines

See also Research Navigator (described below)- Apply and Manage tabs

== Research Navigator ==
http://navigator.partners.org

Web-based portal that consolidates all Partners research websites, intranets and online resources. Members of the research community are encouraged to log into Research Navigator each day for:

 * consolidated view of pending tasks in InfoEd and Insight
 * information, tools, forms, contacts, and resources for entire grant lifecycle
 * detailed information and templates for IRBs
 * latest news and announcements from Partners Research Management and research community

== Renewing Training ==
=== IRB ===
You must "refresh" your CITI Human Subjects certification every 3 years. If your certification expires, you cannot do any work on the non-exempt studies for which you are on their IRB as study staff. In addition, failure to comply with the human-subject protection continuing education requirements will be considered noncompliance with Partners Human Research Committee (PHRC) policies and should be reported at continuing review as a minor protocol deviation/violation.

Information on how to renew your certification is [[https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Pages/CITI-Program.aspx|here]]. Make sure you are taking one of the "Biomedical Research Investigators and Key Personnel" refresher courses. (You should have completed the Biomedical Basic course, not the "Social & Behavioral Research" or "Good Clinical Practices Research" one.) When you have completed your recertification, please email the completion certificate to the lab manager. If you have done some kind of human subjects certification somewhere other than MGH, check with the MGH IRB to see if it is valid.

Additional information:

https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Pages/CITI-Program.aspx <<BR>>

[[https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Documents/Detailed%20CITI%20Requirements.pdf|https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Documents/Detailed%20CITI%20Requirements.pdf]]

Instructions to access CITI training (choose Biomedical course wherever it says Responsible Conduct of Research course): https://partnershealthcare-public.sharepoint.com/Pages/CITI-RCR-Modules.aspx

CITI FAQs: [[https://partnershealthcare.sharepoint.com/sites/phrmportal/Lists/FAQs/CITI%20Training.aspx|https://partnershealthcare.sharepoint.com/sites/phrmportal/Lists/FAQs/CITI%20Training.aspx]]

=== Safety ===
You must renew your fire safety training every year. If applicable, you must also renew your wet lab and shipping hazardous substances trainings, annually. Once you've completed the required training, '''email a transcript of your training to the lab manager'''.

Here are the various safety trainings you are required to renew each year:

''For Non Wet Lab Personnel'': <<BR>> Training is [[http://www.healthstream.com/HLC/Common/Course/CourseDetails.aspx?returnurl=/HLC/Student/MyLearning.aspx&courseid=e5682958-c8f1-df11-a1d1-001517135511&courseversion=2&showPreview=g7cwE7BISsM=|here]]. You should receive an email each year asking you to renew this training via Healthstream.

''For Wet Lab Personnel:'' <<BR>>Please complete the following courses ('''Note''': You may or may not be prompted each year to renew these - you must remember to do so on your own):

 * [[http://www.healthstream.com/HLC/Common/Course/CourseDetails.aspx?returnurl=/HLC/Student/MyLearning.aspx&courseid=e5682958-c8f1-df11-a1d1-001517135511&courseversion=2&showPreview=g7cwE7BISsM=|"MGH General Safety Training"]]
 * [[http://www.healthstream.com/hlc/common/course/courseinstancedetails.aspx?courseinstance=33ac2cb3-988f-e511-b396-005056b10657&returnurl=/HLC/Student/MyLearning.aspx|"PHS Research - Research Laboratory Safety General Training"]]
 * [[http://www.healthstream.com/HLC/Common/Course/CourseDetails.aspx?returnurl=/HLC/Student/MyLearning.aspx&courseid=50ff1684-2383-e111-bd11-001517135213&courseversion=1&showPreview=g7cwE7BISsM=|"MGH Research - Bloodborne Pathogen Training"]]
 * [[http://www.healthstream.com/HLC/Common/Course/CourseDetails.aspx?returnurl=/HLC/Student/MyLearning.aspx&courseid=36acd18e-3230-e311-9749-001517135212&courseversion=1&showPreview=g7cwE7BISsM=|"MGH Chemical Hazard Communication in Laboratories"]] - not required but preferred it is completed according to EH&S

== Selecting Benefits ==
Once a year (during late October through November)*, you are able to change your health benefits. For info on the different types of benefits, you can find that here: http://is.partners.org/hr/New_Web/mgh/index.htm (it's an internal website that can only be viewed when connected to the MGH network)

Benefit selection happens through PeopleSoft: https://peoplesoftportal.partners.org/login/login.asp?CTAuthMode=BASIC

If you want to keep the same benefits you currently have, you don't have to do anything except in the case of the Flexible Spending Account or Dependent Care Account where you have to specify a new amount for the next year (if you use those).

*An exception is that you can change your benefits if you have a Qualifying Life event, such as getting married, divorced, having a child, etc. The website above explains instances of a qualifying life event.

For MGH Faculty, you are assigned an individual to answer your benefits questions based on the letter your last name begins with:<<BR>> A-G Susan Frain, 617-726-9264, sfrain@partners.org <<BR>> H-O Linda Gulla,  617-726-9266, lgulla@partners.org <<BR>> P-Z Virginia Rosales, 617-724-9356, vrosales@partners.org

All of these individuals are located in Bulfinch 126 at 55 Fruit Street. The 2014 Benefits Guide for faculty can be found [[http://orientation.massgeneral.org/physicianorientation/pdf/mgpoguide.pdf|here]].


== Maternity / Paternity Leave, etc. ==
=== Leave Policy ===
To be added

=== Lactation Rooms ===
You can find information about on-site lactation rooms (places to pump breast milk) here:<<BR>>
http://eap.partners.org/WorkLife/Lactation_Support/LocationandContacts.asp

With the most pertinent info in this brochure:<<BR>>
http://eap.partners.org/WorkLife/Lactation_Support/2017%20Mother's%20Corner%20Brochure%20EXTERNAL.pdf

In Building 149, the shared lactation room is on the 4th floor of this building, in room 4014.

In order to gain access to it, you will need to call 1-866-724-4EAP '''one week in advance
of needing it ''' for an orientation. 

Note:

1. Equipment must be purchased to work with the lactation room's industrial pump. This equipment likely will not work with your personal pump, if you have one. The industrial pump is expected to be more efficient and productive than the personal pumps. Lactation pump equipment cannot be returned unless it has a seal on it that has not been broken. These factors should all be considered when deciding which pump equipment you may need. 

2. Some lactation rooms are reserved for blocks of time. If a large number of employees require a lactation room in any given month, it may make it difficult to schedule enough time for yourself. You may want to check if there is a schedule and how full it is before you purchase any equipment. 

3. The website says it takes 10-15 mins and the brochure says it takes 15-20 mins to pump. Note, that the
brochure is more accurate. Everyone is different and there are people who exist that are able to pump out all
their milk in 10 minutes but you won't know until the time comes if you will be that person :).

4. You can expect to pump for every feeding you will be missing which is roughly every 2-3 hours for a 2-3 month old.

5. The current law states that "employers must provide reasonable break time for an employee to express breast milk for her nursing child for one year after the child's birth each time such employee has need to express milk". You can read more [[http://www.dol.gov/whd/nursingmothers|here]].



== MGH Discounts ==
http://is.partners.org/hr/New_Web/mgh/mgh_perks.htm

(Below, you can sign up for Perks emails to learn about discount programs, etc.): http://pulse.partners.org/common/index.asp

== Commuter Options ==
MGH Commuter Services [[http://intranet.massgeneral.org/intranet/az_directory/commuter_services.asp|Their website]] 617-724-6588

=== Driving to work ===
 * Charlestown Navy Yard Parking Garage (Building 199) - prices as of 10/2/16
  * monthly pass- unlimited 24/7 access- $120 (taken out of your paycheck after tax weekly) ''' '''
  * or can buy 20 debits (single entry/exit per debit) for $140 - no expiration date

=== Taking the "T" (public transportation) ===
 * Discounted T pass - see their website above for rates

If you initially get a discounted T pass from MGH, but later decide that you want to drive to work everyday and park in the CNY199 Parking Garage, you will have to give up your discounted pass. (You cannot sign up for monthly parking at the parking office in the garage until you have canceled your T pass in !PeopleSoft.) MGH subsidizes the T pass on the basis that that is how you get to work everyday. If you sign up for monthly parking at the garage, they know you are no longer using the T to get to work, so you cannot keep the discounted pass. Unfortunately you cannot just add money at a T ticket kiosk to your existing !CharlieCard that you got from MGH. The MGH Parking and Commuter Services office said this is because our cards are special corporate cards that are encrypted, so you can't add your own money to it. Allison M. went to the MBTA ticket office at North Station in March 2015 and they confirmed this. You must simply get a new !CharlieCard. (You do not have to give them your old MGH card, and Carol didn't say that we had to hand them back into her either.)

=== Benefits for Non-drivers ===
Guaranteed Ride Home: If you take the bus, subway, commuter rail, carpool, vanpool, bike or walk to work, you can receive a free ride home in the event of an emergency or unscheduled overtime. Now you can ease your fears of being stuck at work because of something that may happen once or twice a year. MGH Parking and Commuter Services pays all transportation costs, including tolls and gratuity the program is completely free for you! Register now to get your voucher number for PlanetTran, the Nation's first environmentally friendly livery service. Visit ABCTMA.COM to learn more.

Ridematching: Ever wonder if you may have a neighbor or co-worker whom you could share a ride into work with once or twice a week? You can use our on-line ridematching system to find out if others who live and work near you are interested in sharing a ride in a carpool or vanpool.

Cycling and Walking Rewards: Our “Workout to Work” program provides employees who bike or walk to work. Each month when you submit your miles, biked or walked, to a transportation organization called A Better City Transportation Management Association (ABC TMA), you will be rewarded with free safety equipment and chances to win other prizes.

Vanpool Subsidy: You can receive $220 over six months from the ABC TMA for joining a vanpool. A vanpool of 9-15 riders is the most affordable way to commute to work from New Hampshire, Central/Western Massachusetts and Cape Cod.

Carpool Subsidy: You can receive $210 over six-months when you join an existing carpool or form a new carpool. By covering up to $35 in fuel for six months this program helps reduce your costs of commuting to work.

Express Yourself: If you drive alone you can receive up to $100 per month for three months to purchase an MBTA Express Bus, Private Bus, or MBTA Commuter Boat pass. This can cut the monthly cost of your commute by almost 50%.

REGISTER IN THESE FREE PROGRAMS ONLINE AT www.abctma.com

=== Bicycle Parking ===
As of the end of October, 2014, there is a bicycle cage with ID access inside the garage across from Building 149.  You must go to the garage office (hours: Mon-Fri, 8AM-4PM) and fill out a form with your bike make, model and serial number to get a decal for your bike and to get access to the cage.  There is a one time $10 fee.  Unless you have a decal, MGH security has the right to remove your bike without notice.  The bicycle racks in front of the building are supposed to be reserved for visitors.

= Life Basics =
== Choosing/Being a Mentor ==
Slides from an HMS talk on this topic can be found [[http://www2.massgeneral.org/facultydevelopment/cfd/pdf/20121116CHADDMentoring-Rollins.pdf|here]].

== Taxes ==
Partners says: "Foreign Nationals have very specific tax issues. If you are a Foreign National, please contact one of the following individuals immediately for assistance:<<BR>> Roy Sheldon Telephone: 617-724-5579 Email: rsheldon@partners.org <<BR>> Steve Connelly  Telephone: 617-643-3689 Email: seconnelly@partners.org

The Partners International Office provides more tax information and resources on their website: http://pips.partners.org/life-in-the-united-states/banking-and-taxes/taxes.aspx. This page is good to visit, especially if you're a new employee and started your job towards the end of the tax year for which you are filing. If you spent less than 183 days in the US during the tax year for which you are filing, you should file as a non-resident and the link above has information on how to access free filing software for non-residents.


== Travel Safety ==
Get tips before your trip and alerts during your trip through MGH: http://intranet.massgeneral.org/id/travelsafe/

== Ergonomics ==
Anastasia Yendiki is a Partners certified ergonomics coach. Please see her if you have any pain or discomfort that you think is associated with how you use your workstation. The Haworth desk chair that most of us have has many degrees of freedom so it can most likely be adjusted to fit you, but it's unlikely that it's adjusted perfectly for you just the way you found it. Small changes can make a lot of difference if you're sitting at your desk for several hours every day.

Partners ergonomics also has a lot of useful info on their site, including a self-assessment questionnaire ("assess your workstation" on the blue side bar on the left):

 . http://pulse.partners.org/Ergonomics/ErgoHome.html
