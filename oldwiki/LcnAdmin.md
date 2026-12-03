#acl LcnGroup, SamMehl:admin,read,write,delete,revert
''This page is readable only by those in the LcnGroup.''

== For the most up to date information, please see our LCN SharePoint Site ==
[[https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Administrative-Resources.aspx]]

<<TableOfContents>>

= The Office =
== Important Phone Numbers ==
 * Security Desk x6-5400
 * Environmental Health and Safety, '''Martinos office''' - x6-0191 (first contact for chemical spills, hazardous waste removal)
 * Environmental Health and Safety, '''MGH main campus office''' - x4-8419 (call for seriously hazardous chemical spills, report fire hazards, chemical exposure, etc. Do not call for waste removal)
 * Buildings and Grounds - x6-5270  (fix broken fixtures, change light bulbs,  move furniture, install whiteboards etc.)
  * You can submit work orders online [[http://webmaint.partners.org/webmaint/portal.aspx|here]]. It requires your Partners password. Building issues such as loud vents or temperature issues do not require a fund number.
 * Environmental Services - x6-5490 (book conference rooms, housekeeping issues); or email CRIVERA3 at PARTNERS dot ORG [Carlos Rivera, day time supervisor] or STaylor29 at Mgh dot Harvard dot Edu [Seymour Taylor, night shift supervisor] 
  * You can see conference room availability through your [[https://outlook.partners.org/owa/auth/logon.aspx?replaceCurrent=1&url=https://outlook.partners.org/owa/|Partners email]]. Click on Public Folders (bottom left once you're logged in). From there, click on the arrows that precede the following words: Partners > MGH > Research Affairs > Conference Room. You cannot book a room through the website, you can only see availability.
 * MGH Operator x6-2000
 * Bruce - x6-4897
 * Allison - x6-4050
 * RA Desk Phone - x6-6598
 * Biochem lab - 643-3699 (our lab downstairs)
 * Fax machine - 617-726-7422
 * Bay 5 - x4-8840
 * RF Lab/Azma - 643-5106
 * Parking - x4-6588
 * Polycom phone # in Chesler or Room 2695 - 617-724-8406
 * Cafeteria - 617-643-0688

== Our address ==
Our room # is 2248 but the Admin office where mail goes is 2301. Our full address is: <<BR>>Massachusetts General Hospital <<BR>>Athinoula A. Martinos Center for Biomedical Imaging <<BR>>Bldg. 149, 13th Street, CNY 2301 <<BR>>Charlestown, MA 02129

== Directions to our location to send to others ==
You can find directions to our location here: <<BR>> https://surfer.nmr.mgh.harvard.edu/fswiki/DirectionsCNY

= IRB, UNIX, and WIKI groups to choose from =
''''' Important: ''''' '''Before any individual can be put in a group associated with an IRB or on an IRB protocol, they must get their [[https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Pages/CITI-Program.aspx|CITI certification]] by completing the ''''''__Biomedical Research Investigators and Key Personnel __'''__BASIC__'''__ Course__. If their certification has expired, they must be removed from the IRB protocol before any changes can be made to it. Information on how to renew your certification is [[https://partnershealthcare.sharepoint.com/sites/phrmResources/t/Documents/Detailed%20CITI%20Requirements.pdf|here]]. '''

----------
Data on the wiki and on the network is restricted to users based on IRB permissions. Below you will find tables that list existing IRB protocols, UNIX groups, and wiki groups. Before someone may begin working on a project, they must be added to the corresponding IRB/UNIX/wiki groups to access that data (some exceptions apply in the case of exvivo data - see group 'recon' for more information). 

The table of UNIX groups shows all existing group restrictions governing the lab's data. Please read the restrictions for each group before adding a user to that group. If help is asked to add a user to one of these groups, they will check with Allison to make sure it is okay.


'''UNIX GROUPS:'''
||'''Group''' ||'''Project associated with''' ||'''IRB associated with''' ||'''Scanner account associated with''' ||
||lcnweb ||anyone that wants to edit the lcn website ||none; default group for new users without IRB certifications ||n/a ||
||recon ||exvivo-related; no identifiable data or demographics should be associated with this group ||open to collaborators not on IRB ||pmb ||
||pmb ||exvivo-related: access to demographics; only for study staff on pmb irb ||pmb IRB ||pmb ||
||fsdev ||tutorial data, binaries, !FreeSurfer testing ||n/a ||n/a ||
||fsbuild ||only for developers who check stuff in ||n/a ||n/a ||
||b40atlas ||!FreeSurfer atlas directories ||special permission from Randy Buckner for atlases (has been given to everyone in lab) ||n/a ||
||birn ||any invivo scans we collect (i.e. connectivity study), birn-related data ||birn IRB ||cfi, wmf, hcp ||
||birnirb ||any invivo scans we collect (i.e. connectivity study), birn-related data: access to invivo scan demographics; only for study staff on birn irb ||birn IRB ||p41 ||
||vetsa ||invivo VETSA study ||vetsa irb ||lts ||
||fhs ||invivo FHS data ||fhs irb ||n/a ||
||histo ||Jean's stuff ||pmb irb ||n/a ||
||p41 ||related to p41 grant ||varies: pmb & birn ||p41 ||
||acqp41 ||Larry's acquisition p41 grant ||Larry's IRB ||? ||
||reconx ||for users who want to work with their data on our network but we don't want them to have access to any other groups ||n/a ||n/a ||
||seq ||Andre's stuff ||Andre's development IRB ||seq ||
||c4026 ||Robert Thomas sleep study ||Robert's IRB; accessing the corresponding cluster space is restricted to certain machines (andromeda, dharma, sangwoo, atlas, tanha, crash, deqi, guasha) ||? ||
||n/a ||Koen Automated Segmentation of Subregions of MTL grant ||Koen MTL irb aka invivo hp ||sub ||
||fcd ||Focal Cortical Dysplasia data ||FCD IRB ||n/a ||
||connecto ||Larry's p41 and connectome grants ||Larry's IRB ||hcp ||
||vessel ||David Salat's bay 7 data collected for Martin's Longitudinal grant ||David's cerebrovascular IRB ||fre ||
||exc ||TBI project (Brian Edlow's internal study & u01 grant) ||Brian's Ex Vivo Connectomics (EXC) IRB ||bed (internal study), lat (U01) ||
||response ||Brian Edlow in vivo TBI project ||Brian's response IRB- "Advanced MRI for Predicting Recovery of Consciousness after Traumatic Coma" ||n/a- scanned at main campus ||
||cimbi ||Doug's PET grant data ||Doug's IRB ||n/a ||
||areg ||!AutoRegister ||Elizabeth Gerstner's "Advanced MRI Applications Development" ||n/a- we are not on the scanner accounts associated w/ this IRB ||
||ucthiv ||Andre's HIV project with collaborators in South Africa (at UCT) ||hiv IRB ||n/a- scanning done in South Africa ||
||cmet || CorticoMetrics work - so cmet people can access data for their projs have permission to. || n/a || n/a ||
||lzmit || Lilla's project w/ Nancy Kanwisher || Kanwisher/sound + music/Lilla's irb || ?||
||fsmaint || FS Maintenance grant || FSM irb || surf ||

When wiki pages contain data locations or other sensitive information, their access is restricted based on IRB permissions. Below is a list of all existing wiki groups that permissions can be restricted to.

'''WIKI GROUPS:''' <<BR>> AdminGroup --> only individuals on all IRBs can be in this group <<BR>> BirnGroup --> only individuals on the BIRN IRB can be in this group <<BR>> FHSGroup --> only individuals on the FHS IRB can be in this group <<BR>> ExvivoGroup --> only individuals working with ''our'' exvivo data should be allowed in this group <<BR>> SalatGroup --> this group is managed by David Salat <<BR>> BabyBrainGroup --> this group is managed by Lilla <<BR>> LcnGroup --> all members of the lab should be in this group <<BR>> TraculaGroup --> this group is managed by Anastasia <<BR>> VetsaGroup --> only individuals on the VETSA IRB can be in this group <<BR>> CmetFcdGroup --> only individuals on the FCD IRB can be in this group <<BR>> TbiGroup --> only individuals on the EXC IRB can be in this group

'''IRB PROTOCOLS:'''
||'''nickname''' ||'''purpose''' ||
||pmb ||''exvivo projects'' ||
||vetsa ||''VETSA study '' ||
||invivo hp ||'' Koen's hippocampus project (invivo)'' ||
||fhs ||''Framingham Heart Study'' ||
||birn ||''for any invivo scanning or data'' ||
||old seq ||''closed to data analysis; not to be confused with Andre's seq group (different IRB)'' ||
||new seq ||''Andre's current IRB for sequence development'' ||
||fcd ||''For Bruce and Nick's focal cortical dysplasia project '' ||
||hiv ||''Andre's South Africa collaboration for HIV-infected kids'' ||
||cerebrovascular ||''David Salat's IRB for bay 7 imaging being used for the longitudinal grant '' ||
||tumor ||''Martin's retrospective tumor drug project '' ||
||Martin's ADNI ||''Martin's exempt ADNI pilot grant '' ||
||Iman's ADNI ||''Iman's exempt ADNI pilot grant '' ||
||pet ||''Doug's PET grant '' ||




= LCN Basics =
== Lab Mailing lists ==

To subscribe to the lcn mailing list or see who is on the lcn mailing list, you can do so here: https://mail.nmr.mgh.harvard.edu/mailman/listinfo/lcn
You will need the password you used to subscribe to see who is on the list. 

There is also an lcn-faculty mailing list that you should be on if you are faculty. 

And there is a mailing list for collaborators who are interested in attending our lab talks but who do not need to get emails related to lab practicalities as they would if they were on the lcn list. You can subscribe to it here: https://researchlistweb.partners.org/list/w/lcn-guests/subscribe_lcn-guests.aspx
And unsubscribe here: https://researchlistweb.partners.org/list/w/lcn-guests/unsubscribe_lcn-guests.html 


== Lab Calendar ==
Subscribe to the lab google calendar to see upcoming lab meeting details and other events. Email the lab manager with the email you want to use to access it (gmail preferred).

Lab meetings are Wednesdays at 2pm in Chesler Library. Lab meeting agendas or cancellations are emailed out a day or two before the meeting.

== Machines in the lab ==
For a list of machines in the lab, see [[LCNComputers]]. You will find their location, user, and back-up scheme. Also here is information on how to determine the amount of RAM and space there is in a machine. If you need a machine to process data, please contact the lab manager before doing so. For any machine you use, either for processing or storing data, your name should be next to that machine on the [[LCNComputers]] list. For storing data, [[LcnData]] can give an overview of our current data and space locations. To request new storage space for your data, please complete this [[https://docs.google.com/forms/d/e/1FAIpQLSfCEHC_gb5o_tXM15Hqgsn7Wep08CxoPn3zTUO2Xd-8LXnymw/viewform?usp=sf_link|Google Form]] for approval by the lab manager. Again, please do not begin using a machine for storing data or processing without filling out this form or speaking to the lab manager (in the case of processing) first.

There is a limited number of gigabit ports (where data transfer speeds will be much faster). We are currently trying to map these out.

'''Help! My computer is frozen''' or '''I need to move my machine elsewhere!'''<<BR>> If your machine is frozen:

 1. ssh to it from another machine, i.e. {{{ssh erdos}}}
 2. run 'ps aux' and kill the offending process, i.e. '{{{kill}}} process#'. The process number is the first set of numbers on that processes' line.
 3. If the above doesn't work, follow the directions below for what to do before turning off a computer and then run '{{{halt}}}' to reboot.

=== If you need to turn off a computer in the lab, please follow these procedures: ===

 1. Run 'top' in a terminal window to see if anyone is actively running any processes on it
 2. Run 'last' and 'w' to see who generally accesses that machine and the most recent dates they needed it
 3. Check the local disk space at /space/machinename/*/users to see who saves files there
 4. Email the above users to make sure it will not interrupt their work if you shut down the machine. When in doubt, email the lcn mailing list.

=== If you need to move the location of a machine, please follow these procedures: ===

 1. Connect a laptop to the exact network port you intend to switch the machine to. Browse to http://www.martinos.org/IP and record the IP address it tells you.
 2. If the IP address at the current network port matches the IP address at the port it will move to, no reconfiguration is needed. If they do not match, help will need to put in a request to have Partners reconfigure the IP address *before* you shut it down and move it. This could take a day or two.
 3. Email help AT martinos dot org and tell them the machine you plan to move, the seat or office # it is currently at, the seat/office # it will be moved to, and the IP address you got in the previous step. At this point, they will put in the request to reconfigure the port if necessary. '''Note''': If the computer has more than one ethernet network controller in it (where the ethernet cable plugs into the machine), you must continue to use the same one that the ethernet cable is plugged into when the machine is moved.
 4. Do not move the machine until help says it is okay.
 5. Follow the procedures mentioned previously for determining who to alert that the machine will be switched off.

Gigantor is a machine in the lab used solely to archive data (and doesn't have a keyboard/monitor/mouse attached to it).  For information on how to shut it down, restart it or store data there, see GigantorArchive .

=== To Retire an LCN Machine ===

 1. Contact all machine users to clear their data or copy it elsewhere. If a user has left the center and you need to delete their files but can't due to permissions, then you need to contact help who can delete it as root.
 2. Once data has been cleared, and the machine is ready to be shut off, email help to let them know it's being retired so that they can remove it from their billing inventory. Always CC the Lab Manager.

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
 1. Set up terminal access. On windows, you can use putty. On macs, you can use the same alias I have for ssh'ing from the Mac terminal.
 1. Set up x2go, nomachine (see [[https://surfer.nmr.mgh.harvard.edu/fswiki/LcnTechFAQ|here]] for nomachine set-up steps), and/or vnc to have GUI access to your desktop and to the MRI scanners.
 1. Set up emails so they go to a friendly email program on the laptop.
 1. Make sure your laptop is encrypted.
 1. Make sure you have a back-up scheme set up which backs up your data frequently.
 1. Use the PEAS system to get all the software you'll need from Partners without having to pay extra for it.
 1. Let Allison Stevens know if you need any software to get your job done: Photoshop, Endnote, Adobe Acrobat, etc.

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
 
alias door='ssh mf223@door.nmr.mgh.harvard.edu'
alias moshdoor='mosh mf223@door.nmr.mgh.harvard.edu'
alias setupx2go='ssh -f -N -q -L5022:monster:22 -l mf223 door.nmr.mgh.harvard.edu'
 
 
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

=== Useful commands for learning about a machine ===
Before running any of the commands below, you must ssh to the machine if you are not already working on it. 

To learn the operating system version, do:
{{{
cat /etc/issue
}}}

To learn how much RAM a machine has, do:

{{{
free -g
}}}

which will display it in GB. Use '-k' for KB. Running the above command will show something that looks like:

{{{
              total        used        free      shared  buff/cache   available
Mem:             94           6          76           0          10          86
Swap:            23           0          23

}}}

On the 'Mem:' line, under 'total', you can see how much RAM the machine has. The number under the 'free' column in the -/+ buffers/cache row will show how much memory is currently free on the machine. 

Still looking at memory on a machine, running:
{{{
top
}}}

will show you how much memory freeview or another process uses. Look under the 'RES' column to see the physical memory being occupied.

Viewing exvivo data on freeview can easily take up to 46GB of RAM. This will display smoothly if done on a machine with 64GB RAM. It will be choppy on a machine with 48GB of RAM. A fast processor and fast graphics card will also help things display smoothly (i.e. the machine odin, circa 2012, was good enough for this).

To see how much space is free on a machine's hard drive, you must cd to the hard drive location, i.e.:
{{{
cd /space/andromeda/1
df -h .
}}}

This will show a result that looks like:
{{{
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3       1.8T  950G  812G  54% /local_mount/space/andromeda/1
}}}
Look under the 'Avail' column to see how much free space there is to save data. In the above example, there is 812GB of space free on the hard drive andromeda/1.

The above is just one of andromeda's hard drives. Change the '1' to subsequent numbers to see how many hard drives exist. 

''Tip'': If when you run the {{{df}}} command, you see homes:/local_mount/homes/ as the output, then you are checking the free space in your home directory and not the free space on the machine you are using. Space in your home directory is not tied to your physical machine but rather it is tied to servers maintained by the Martinos Center Helpdesk. To see the available storage space on another machine or server, follow the tips outlined on [[LcnData]].

=== UPS info ===
APC P1000 = APC UPS Pro 1000 (1000 volt-amperes = 750 watt load capacity)<<BR>>
APC C1000 = same as above but with power conditioning <<BR>>
There are newer/older versions with the newer models being smaller, lightweight, and they are rectangular/stand vertically.  Two large Dell machines can share a single APC 1000.  The load average read out on the UPS front panel will show how much capacity (in percent) is used.  Machines that share a UPS have an asterisk, plus sign, etc., after their entry in the table.

APC S750 = APC UPS 750 (750 volt-amperes = 500 watt load capacity) with smart sensing<<BR>>
APC E750 = smaller version of the above that lie flat on the floor w/o smart sensing<<BR>>
These are used on the smaller/low profile Dell machines which do not consume as much power as the larger Dell machines.  There are new/old versions of these with the newer ones being smaller (with less power conditioning, etc.).



=== List of Ethernet ports (old info) ===
'''Ports that start with a 6 are gigabit ports.'''
||Ethernet Plate ||A ||B ||C ||D ||
||2247  2-42 ||6-7 ||n/a ||n/a ||
||2247-1 ||2-43 ||6-8 ||2-44 ||6-9 ||
||2247-2 ||2-45 ||6-36 ||n/a ||n/a ||
||2247-3 ||2-46 ||6-30 ||n/a ||n/a ||
||2247-4 ||2-47 ||6-1 ||2-48 ||6-2 ||
||2247-5 ||3-1 ||6-34 ||n/a ||n/a ||
||2247-6 ||3-2 ||6-27 ||n/a ||n/a ||
||2247-7 ||3-3 ||3-4 ||3-5 ||6-28 ||
||2247-8 ||3-6 ||3-7 ||n/a ||n/a ||
||2248  3-8 ||3-9 ||6-44 ||n/a ||6-45 ||
||2248-1 ||3-10 ||3-11 ||n/a ||n/a ||
||2248-2 ||3-12 ||6-6 ||n/a ||n/a ||
||2248-3 ||3-13 ||3-14 ||n/a ||n/a ||
||2248-4 ||3-15 ||6-19 ||n/a ||n/a ||
||2248-5 ||3-16 ||3-17 ||n/a ||n/a ||
||2248-6 ||6-13 ||3-18 ||n/a ||n/a ||
||2248-7 ||3-19 ||6-12 ||n/a ||n/a ||
||2248-8 ||3-20 ||6-20 ||n/a ||n/a ||
||2248-9 ||3-21 ||6-5 ||n/a ||n/a ||
||2248-10 ||3-22 ||6-25 ||n/a ||n/a ||
||2248-11 ||3-23 ||3-24 ||n/a ||n/a ||
||2248-12 ||3-25 ||6-32 ||n/a ||n/a ||
||2248-13 ||3-26 ||3-27 ||n/a ||n/a ||
||2248-14 ||3-28 ||6-26 ||n/a ||n/a ||
||2248-15 ||3-29 ||3-30 ||n/a ||n/a ||
||2248-16 ||3-31 ||3-32 ||n/a ||n/a ||




7/21/15- 2248-6 B is now a gigabit port. (Partners IT upgraded it.) A is not a gigabit port. (not sure how to get these numbers above- Allison M.)


== Using the Wiki ==
The wiki is a great place to document your work as you go and a great resource for learning. It can be frustrating to work with at times. Here are some tips:

 1. If you are going to a wiki page that is not viewable to the public, you must use https and then log in using your wiki username in order to view it.
 1. If you want to edit a a wiki page, you must use https and then log in using your wiki username in order to view it.
 1. If you are searching for content on the wiki, enter the search term in the box at the top right and then click "text". Choosing "title" or just hitting enter rarely finds you all the results.
 1. Sometimes it seems that you can get into an annoying cycle where you log in, click edit, and then it tells you that you are not logged in. This seems to happen if you are also logged into any website that uses your Martinos Center account. There are two ways around this. You could use a different browser for logging into the wiki. Or, you could clear your cache and try logging into the wiki again.
 1. If you want to edit the wiki, you can choose to edit text or edit GUI (you can only see both options when using Firefox, not Chrome). If you want to make a table, it is best to do this through the text editor.
 1. You can choose to subscribe to a page that way you are alerted whenever it is updated. On the same note, if you are updating a page and don't want an alert to go out, click the "Trivial change" box before saving your changes.

== LCN online notebook ==
You can find some helpful tips from the life-practical (the process of getting a bank account for someone who just moved to the U.S.) to work-helpful (common commands used in exvivo processing): www.evernote.com username: lcn149 password: ask Allison

== LCN WetLab Wiki ==
If you will be using the wet-lab, this wiki is a good place to go for guidance on common procedures and protocols: https://surfer.nmr.mgh.harvard.edu/fswiki/WetLab

== FreeSurfer Course Information ==
Just about everything you need to know about the !FreeSurfer courses we host can be found [[https://surfer.nmr.mgh.harvard.edu/fswiki/FreesurferCourses|here]]. Links to all the pertinent course websites & directions on uploading slides to the wiki and checking them into CVS are located there.

== Printer Troubleshooting ==
Our printer is HP CP4525 

Collection Unit HPCE265A

Transfer kit HPCE249A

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

=== Launchpad ===
To get access to the computational clusters, specifically launchpad, email help@nmr.mgh.harvard.edu and cc your supervisor when you ask for a launchpad account. Information on how the clusters work can be found in the two links below. ''' '''

https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/computation.php <<BR>> https://www.nmr.mgh.harvard.edu/martinos/itgroup/launchpad.html ''' '''

=== MLSC Cluster ===
Since Launchpad is physically located in Needham, MA and can take a long time to send someone to repair it, the Center introduced a new cluster called the MLSC Cluster or SLURM. If you want your lab to to use this cluster send help@nmr.mgh.harvard.edu an email with the group name preferred to use on SLURM and who should be allowed to use SLURM in that group.<<BR>>
   * '''See this website for more info:''' https://it.martinos.org/mlsc-cluster/

==== How to Submit a Job ====
Launchpad/nike/etc. are the cluster of nodes we have here where we can process data. You could process the data on your machine, but that would take longer and slow down your machine. When we send it to the cluster, there are faster processors and much more of them to split up all the jobs we (and everyone else in the center) is sending to them. Essentially, you have to log in to the cluster, tell it what command (job) you want it to run, and it will find the best node to run that command on.


This is how you would do that:

{{{
ssh launchpad
cd /path/to/data
source /whichever/freesurfer/version/using
setenv SUBJECTS_DIR /path/to/data/if/invivo/data
}}}
'''ssh'ing into the cluster is like opening a new terminal window. You have to set all your variables again. If you have aliases that do that, you just need to run those again.'''


To submit a job:
{{{
pbsubmit -f -m username -c "ENTER COMMAND HERE"
}}}
'''"pbusbmit" is the submit command. -f and -m tell it to send an email to the username provided once the job is complete. -c will always proceed the command you want to run enclosed in quotes.'''
<<BR>>
<<BR>>
So if I made edits to a subject called mysubject and wanted to rerun it, I would do:
{{{
pbsubmit -f -m astevens -c "recon-all -make all -s mysubject"
}}}

It is a good idea to read the documentation Paul will send/sent to you with your account. To sum up the most important parts, do not run anything on the cluster itself i.e. don't run the job without the submit command because that will start the processing on the cluster which is only supposed to assign jobs to nodes - this will slow it down making everyone mad at you when their jobs aren't getting submitted. Don't try to open freeview or tkmedit in launchpad or seychelles. This will slow it down and again people will be mad.



Once a job is submitted you will see something like this on the screen:
{{{
Opening pbsjob_75
qsub -V -S /bin/sh  -m ae -M astevens /pbs/astevens/pbsjob_75
1034860.launchpad.nmr.mgh.harvard.edu
}}}
'''This would mean it is job number 75 I am running'''

If you would like to see all the jobs that are running, type:
{{{
qstat
}}}
<<BR>>
If you want to see only the jobs you are running, type:
{{{
qstat|grep astevens
}}}
'''Replacing my username with your username. We are only allowed to run 60 jobs at a time.'''
<<BR>>
If I wanted to delete job 75, I would do:
{{{
qdel 1034860
}}}
 *Note that this is the number that proceeds ".launchpad.nmr.mgh.harvard.edu"


When the job has finished you will get an email that looks like:
{{{
PBS Job Id: 1034860.launchpad.nmr.mgh.harvard.edu
Job Name:   pbsjob_75
Execution terminated
Exit_status=0
resources_used.cput=00:10:58
resources_used.mem=2816332kb
resources_used.vmem=3079348kb
resources_used.walltime=00:28:26
}}}
'''As long as it says exit status is 0 that means it finished running the entire command. If it has a number other than 0, there must have been some error that prevented it from completing the command. It could be 1 or 127, doesn't matter - you'll have to look into the log to see what went wrong.'''


To do this in launchpad, you would do:
{{{
more /pbs/username/pbsjob_##.e*******
}}}

where ## would be your job number, like 75, and ****** would be that 7 digit number you would use to delete a job. So it would look more like this:
{{{
more /pbs/astevens/pbsjob_75.e1034860
}}}
 *usually if you type the job number then .e and hit tab, it will complete the rest for you. This is the error log. If it doesn't show anything helpful or anything at all, try looking at the output log which will show everything that was run and at the bottom the error should be listed:
{{{
more /pbs/astevens/pbsjob_75.o1034860
}}}
<<BR>>
To see the command you ran and whether a job is running or completed, you could type:
{{{
more /pbs/astevens/pbsjob_75.status
}}}

If the error is a FreeSurfer processing error (and not just a launchpad failure), the error can also be found in:
{{{
mysubject/scripts/recon-all.log
}}}


==== Remote Access ====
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

=== Accessing Publications Online ===
Below you'll find tips for how to access and download papers from online libraries.

With your Partners account, you can search and download papers from MGH eTreadwell Virtual Library: https://library.massgeneral.org

You can also search and download papers on Google Scholar through library proxies with a Harvard account: https://scholar-google-com.ezp-prod1.hul.harvard.edu

Or if you have an MIT account: https://scholar-google-com.libproxy.mit.edu

Additionally, sometimes only one of the libraries is subscribed to a journal. If one link doesn't provide access,  you can still try the others. Also, those who don't have Harvard IDs can ask their PIs to apply for a library card on their behalf. Finally, if you use Chrome, there is also a browser plug-in that works with the Harvard (https://library.harvard.edu/services-tools/libx) and MIT (https://libguides.mit.edu/libx) libraries.

=== Poster Printing ===
All info is here: <<BR>> https://www.nmr.mgh.harvard.edu/martinos/userInfo/computer/posterPrinting.php

Don't wait until last minute or there will be a long queue!

== Why & How Schedule ==
A lecture series that teaches the basics of a wide variety of topics: <<BR>> https://gate.nmr.mgh.harvard.edu/wiki/whynhow/index.php/Main_Page

== Grant Information ==
=== Grant Submissions ===
These links are pertinent:<<BR>> http://martinos.org/martinos/userInfo/grants/planSubmit.php <<BR>>http://martinos.org/martinos/userInfo/grants/index.php

=== Private Funding Opportunities ===
MGH lists numerous opportunities here: <<BR>> http://www2.massgeneral.org/facultydevelopment/orcd/faculty-research-funding.html

=== Martinos Center Grant Writing Group ===
The group will (1) offer a place to share and critique proposals in progress, and  (2) have individual investigators talk about their experiences in  developing grants.

https://mail.nmr.mgh.harvard.edu/mailman/listinfo/writing

To hear about more opportunities, subscribe to this newsletter:<<BR>> http://researchlistweb.partners.org/list/w/mgh/subscribeMGH.html

=== Learning the Process ===
MGH periodically offers a course on applying for a K award. Information about this can be found here: https://hub.partners.org/crp/recordings-and-handouts?course_filter=8098771

== MRI Scanner Info ==
=== MRI Safety and Operations Training Manual ===

Here is a path to a Martinos Center MRI Safety and Operations Manual: /autofs/space/vault_006/exvivo/exvivo_data_collection/scanning_instructions/MRI_safety_operations_manual_MIT.pdf

=== MRI schedules ===
(where we can sign up for time on the scanner):<<BR>> https://www.nmr.mgh.harvard.edu/facility/schedule/index.html

=== Time Slot Rules ===
Policy: Slots on large bore scanners (bays 1-8) must be cancelled at least 48 hours in advance otherwise your fund will be charged for the time regardless of you not using it. For small bore scanners, you must cancel the slot at least 24 hours in advance. (As of January 2018)

==== Grabbing Slots ====
 * Any slot that is listed as 'OPEN' can be grabbed. If there is a time you would like for which no slot exists (for example, 6-7am), email mri-time to request the slot and they will add it to the schedule. (For bay 5, you can add these slots yourself with the 'Add' button.)

 * For all slots you take and are assigned, you must enter the names of the individuals who will be doing the scanning during that slot in the Notes section. To do this, click on the slot and then click "Edit Note". If you do not have names in the "Note" section then Mary or Larry can give the slot to someone else.

 * You can sign up to be notified when slots are released. Most often these are slots in the immediate future but you'll also see slots that are released far in advance: https://www.nmr.mgh.harvard.edu/facility/secure/schedule/notify.html   Under Bay 4, for example, you would select "Open" to receive these notifications.

==== Canceling Slots ====
 * Slots must be cancelled with enough notice or you will be charged for the slot.  A slot may be cancelled without enough notice and not be charged if you have a valid excuse like "last minute subject cancellation", "subject illness", "subject no-show", "subject discomfort", "gradient or coil that everyone uses was broken". If the slot was assigned to a development account, there is no scan account that can be charged according to Karen Dervin (exception: slots that have both a funded & development account linked to it might see their funded account charged!); however, it is poor conduct to be careless about slots others in the Center may need and we may be reprimanded for being so careless.

 * Cancellations that are less than 48 hours (24 for small bore) in advanced must be emailed to mri-time. Be sure to open the slots on the scanner schedule as well so others may grab that time. If you have a valid excuse, make sure to include it in the email so you don't get charged. While you don't have to do this, you could also email mri-scan about the cancellation so others are alerted to the open slot. This might be a good idea if it's a highly coveted slot/bay or close to a major conference deadline.

 * If you are canceling with more than 48 hrs notice, just open the time on the schedule. No emails to anyone are required. (Go to the scanner schedule, click on scan slot, then click "unassign".)

 * If you are done with your slot early you must release the slot by emailing mri-time@nmr.mgh.harvard.edu. This allows other groups to use the slot if they need to.  If it is a slot you think others want, you could email mri-scan@nmr with a subject line saying something like "Bay 4 free until 11am today"  and then in the email you would write "due to early finish" or any other reason that you are finished early. Be sure to open the slots if it's more than one 2 hour block. You can ask mri-time to help with that if it appears as one long block of time on the schedule.

 * If you are billed for a slot & you shouldn't have been, email (mri-time) reminding them of how the cancellation was done. Karen Dervin will respond.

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
### * Call Environmental Services - x6-5490 or email CRIVERA3 at PARTNERS dot ORG to book conference rooms
###  * You can see conference room availability via Outlook if you use the Partners Outlook program (not the web-based app) to view your Partners email.You cannot book a room through the calendar, you can only see availability.
 * To book meeting spaces use the scanner schedule found at:<<BR>> https://www.nmr.mgh.harvard.edu/facility/schedule/index.html 
    * '''10th Floor Conference room''': select 10th Floor 10075 (Large)
    * '''South Central Conference room''': select South Central Conference room(SCRL)
    * '''Confab Rooms on the 10th floor''': 10077, 10113, 100132
    * To book the Chesler Library, email Donna Crowe (donna [at] nmr ...).  This may be harder to book, so try to do it farther in advance. If Donna is away, Stacey Ladieu (sladieu [at] nmr ...) or Monica Langone (mlangone [at] nmr ...) can access the calendar to book it or check reservations.
 

If you are desperate to find a place to meet last minute or have some other constraint, you may be able to use Bruce's office. Availability for his office can be seen  [[https://calendar.google.com/calendar/embed?src=skrlilj01671u4gl45jl0aacvo@group.calendar.google.com&ctz=America/New_York|here]].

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

== Video Conferencing in the 10th floor confab rooms ==
1) Connect your laptop to be able to share your screen as usual with the VGA/HDMI cable
2) Switch on the Yahama speaker by touching what look like icons on the front of the speaker but are in fact buttons.
3) There's a second set of cables by the other dongles with a thinner, shinier black chord - this is for the speaker/audio system. Connect the USB chord to your laptop as well
4) From your conferencing application (Skype/go-to-meeting etc.) you'll need to explicitly select the Yamaha system for camera and audio. Otherwise the app will continue to use the default internal audio/camera systems from your laptop

== Video Conferencing in the Main 10th Floor Room ==

* Choose PC1 on the console<<BR>>
* The screen will come to a windows login, enter your partners credentials *(use the wireless keyboard that's in the room)<<BR>>
* Open Skype/Zoom or whichever conference app you'd like to use<<BR>>
*Log in with your personal app credentials. Ensure video and audio settings are linked to the system (should be the default)<<BR>>
* Volume can be changed on the console that's on the table. Icons on the right of the screen.<<BR>>

For problems with any of the cables in the 10th floor conference rooms, contact Laurie Paris (lparis1@partners.org) who is the martinos center contact with Red Thread, the company in charge of conference system maintenance.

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

== Purchasing an item for the lab ==
''1. Find the item that your PI, fellow RA, post-doc, etc. has requested from an approved vendor's website'' (links are below)
  Approved vendors include: <<BR>>
    Chem/Lab supplies: Fisher Scientific, VWR, Genesee Scientific, Westnet, SIGMA/Sigma-Aldrich
    Hardware, software, or office supplies: Staples, B&H Photo, Adorama, & PC Connection
    Furniture purchases: Creative Office Pavilion, Ergo Girls, & Joyce Interiors for furniture purchases. <<BR>>
''2. Request a quote from the vendor.''
 * To obtain a quote from a vendor, find the item on their website and email their customer service or education purchases email address (whichever is available on their website) with subject line 'Quote Request for Insert Item Name Here '. In the email, specify what you would like to purchase, quantity, and that the purchase is for the Laboratory for Computational Neuroimaging, Mass. General Hospital.
   * This can be a slow process from any of our vendors, so if you don't hear back in a few days, call their customer service/education purchases help line and relay that you've email requested for a quote and are still waiting on it.
   *If purchasing from Adorama, also include our customer # 8423755 in your email to expedite receiving a quote <<BR>>

''3. Once you receive a quote, submit an email request to Krystal Whitfield (kwhitfield@mgh.harvard.edu) with a copy of the quote attached.''
 * In your email, detail the vendor, product #, quantity you want, price, description (as it appears in the catalog or on the website), the fund number that will be charged for the purchase (You can get this from Bruce/Allison/Leah), and the quote from the vendor.
 * Krystal sends the request to Accounts Payable who issues a purchase order to the vendor. With purchase orders, the vendor sends us the item and invoice. The invoice gets paid 45 days from the date on the invoice via a check cut by Accounts Payable.

''4. When you receive your package, place the packing slip/invoice in the "2019 Packing Slips" folder''
 * located in the third drawer of the fourth cabinet in the hallway (past the big conference room) on the 10th floor.

<<BR>>
<<BR>>
=== Purchasing chemical/lab supplies ===

Often times, you will be asked to submit a supply order for items in the 1st or 2nd floor wetlabs. These are handled a little differently and do not require a quote.

''Step 1:'' find the item(s) you want to order on an approved vendor's website. If you're not sure which vendor sells the item you're looking for, navigate to
{{{
cd /autofs/space/vault_006/exvivo/exvivo_data_collection/Forms/previous_supply_orders
}}}
and open '''freq_labsupplies_order.xls''' where most of our lab supplies are catalogued.

''Step 2:'' Once you know what items/where you want to order them from, you need to fill out an order form. In that same directory you'll find a '''blank_template.doc''' where you'll need to fill in all of the information you would ordinarily write in the email to Krystal (though you'll still need to send her an email, it will just be briefer because all of the info. she needs is in the order form). An example order form is attached below and previous order forms are all saved in the above directory for reference.<<BR>>
{{attachment:chem.order.example.png||width="600",height="800"}}

''Step 3:'' submit an email request to Krystal. Attach your order form and briefly (and kindly) describe that the Fischl lab would like to place an order using fund # (you can get this from Allison/Leah/Bruce).

<<BR>>
=== Purchasing from Apple ===

''Step 1:'' find the apple product you would like from https://ecommerce.apple.com

''Step 2:'' email the Martinos help desk for a quote

''Step 3:'' email Krystal Whitfield (kwhitfield@mgh.harvard.edu) with the quote from the help desk.
<<BR>>

=== Purchasing from a non-approved vendor ===

Quite honestly, it is best to avoid this scenario and find the item from an approved vendor. However, sometimes odd requests come up and the items simply are not sold by any of our vendors. If this is the case, you have two options.

'''Option #1''' <<BR>>
You can ask the vendor if they would like to become an MGH vendor. You will need to fill out a vendor justification form which illustrates what this vendor sells that you cannot possibly get from an existing MGH vendor. This form and a quote for the item will be sent to Accounts Payable by Krystal. There is no guarantee that the vendor will be approved. If the vendor sells upholstered furniture, they must meet strict Boston fire code regulations to become a vendor.

'''Option #2''' <<BR>>
You can use petty cash for the item. Speak with Allison about this possibility.

##You can use the Partners Education discount at the Apple store for personal purchases. All Apple computers used for business purposes must be enrolled in PEAS and configured to comply with Partners Security & Privacy policies such as encryption. If you use a personal device for business purposes, yes you must be enrolled in PEAS. If you purchase a personal device for personal use only, then you do not have to be enrolled. Essentially if you are using your device to conduct any business, even just read your email, you should be enrolled.

##Krystal sends the request to Accounts Payable who issues a purchase order to the vendor. With purchase orders, the vendor sends us the item and invoice. The invoice gets paid 45 days from the date on the invoice via a check cut by Accounts Payable. If there is an item you need/want that is not sold by an approved vendor, there are two options. You can ask the vendor if they would like to become an MGH vendor. You will need to fill out a vendor justification form which illustrates what this vendor sells that you cannot possibly get from an existing MGH vendor. This form and a quote for the item will be sent to Accounts Payable by Krystal. There is no guarantee that the vendor will be approved. If the vendor sells upholstered furniture, they must meet strict Boston fire code regulations to become a vendor.

##The 2nd option is to use petty cash for the item. Speak with Allison about this possibility.

##MGH no longer reimburses employees for these kinds of purchases (travel & conferences are an exception).

'''MGH approved vendors include''': Fisher Scientific, VWR, Genesee Scientific, Westnet, SIGMA/Sigma-Aldrich for lab supplies. Staples, B&H Photo, & PC Connection for hardware, software, and office supplies. Creative Office Pavilion, Ergo Girls, & Joyce Interiors for furniture purchases.<<BR>>

''Approved Vendors' Websites'' <<BR>>
https://www.fishersci.com/ <<BR>>
https://www.vwr.com/ <<BR>>
https://geneseesci.com/ <<BR>>
https://www.westnetmed.com/ <<BR>>
https://www.sigmaaldrich.com/united-states.html <<BR>>

##=== Purchasing from Apple ===
##In order to purchase a product from Apple, you must request a quote here (https://ecommerce.apple.com) with the username appleproposals@partners.org and password shorM5uQ. When purchasing a Mac, iPad, or display you MUST also purchase the asset tag and delivery service. When your cart is complete, click send proposal and fill in your name, phone number, and email address in the form. Do not remove the email address from the "Send copy of proposal to" field. If you have any questions regarding the quote, email Kevin Black (kblack@apple.com). After receiving a quote, send the pdf to the Martinos help desk for approval. Finally, email Krystal Whitfield (KWHITFIELD@mgh.harvard.edu) the quote and response from the help desk. 

##Educational pricing can be viewed at the Apple Educational online store  here: http://store.apple.com/us-hed.

##When it asks you to enter your school, look for Partners Healthcare System  Inc.

##You can use the Partners Education discount at the Apple store for personal purchases. All Apple computers used for business purposes must be enrolled in PEAS  and configured to comply with Partners Security & Privacy policies such as  encryption. If you use a personal device for business purposes, yes you  must be enrolled in PEAS. If you purchase a personal device for personal  use only, then you do not have to be enrolled. Essentially if you are  using your device to conduct any business, even just read your email, you  should be enrolled.

=== Submitting a Reimbursement ===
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
<<BR>>

=== Purchasing Parking Passes for the lab ===
These are typically for future course attendees and invivo scan participants. 
 1. Navigate to [[https://hub.partners.org/commuters-corner/]] and log in with your Partners username and password
 2. Scroll down to the "Purchase Guest Stickers" Section and select '''Charlestown Navy Yard Guest Stickers (0-24 hours)'''
 3. Fill out information for our lab 
    * Department Name is Radiology
    * Business Unit is 1200
    * PeopleSoft # is the fund number being used to purchase (usually sundry fund for Bruce)
    * Number of Books is how many parking passes you'd like to purchase (Keep in mind, '''the parking passes they come in booklets of 20,''' so if you wanted to purchase 60, you would only put down 3 in the box.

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
 * Notify Monica Langone of your end date and reason for leaving regardless of anyone else you have notified. She is the only one that can stop the payroll and she ideally wants 2 weeks notice to do this.
 * In some cases, you must send Monica and/or Carol a letter of resignation with your last day stated in the letter. This required of postdocs and faculty but not for "non-professional staff" (i.e. RAs, engineers). The letter should include your last date of work at MGH, your forwarding home address, your personal email address, why you are leaving, and if applicable, the address and email address for your new position.
 * Partners requires a written description of "dispensation of all research materials" used during your time here, including the location of lab notebooks and computer files. This should be given to the PI and a copy given to the Lab Manager.
 * Document and update the documentation of all projects you worked on so others can continue or use your work.
 * > You can find the dispensation of research materials document that RAs create before they leave here for all past RAs here: /autofs/space/andromeda_001/users/lcn/DispensationMaterials. These documents hold information about where they left off on certain projects, where things were saved, etc. Using these as examples, from 1 month before you leave you should begin to create your own dispensation document and send this weekly to the Lab Manager, working with them to ensure everything is documented and nothing is forgotten.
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
 * remove person from lcn mailing list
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

If you get injured in the lab, all incidents must be reported on the following website: https://mghresearch.partners.org/safety-page/. Go on the above page and click on “Incident Reporting” under Safety resources and fill out a report on the same day. This can be filled out by the lab manager or the person who experienced the accident.

== Selecting Benefits ==
Once a year (during late October through November)*, you are able to change your health benefits. For info on the different types of benefits, you can find that here: http://is.partners.org/hr/New_Web/mgh/index.htm (it's an internal website that can only be viewed when connected to the MGH network)

Benefit selection happens through PeopleSoft: https://peoplesoftportal.partners.org/login/login.asp?CTAuthMode=BASIC

If you want to keep the same benefits you currently have, you don't have to do anything except in the case of the Flexible Spending Account or Dependent Care Account where you have to specify a new amount for the next year (if you use those).

*An exception is that you can change your benefits if you have a Qualifying Life event, such as getting married, divorced, having a child, etc. The website above explains instances of a qualifying life event.

For MGH Faculty, you are assigned an individual to answer your benefits questions based on the letter your last name begins with:<<BR>> A-G Susan Frain, 617-726-9264, sfrain@partners.org <<BR>> H-O Linda Gulla,  617-726-9266, lgulla@partners.org <<BR>> P-Z Virginia Rosales, 617-724-9356, vrosales@partners.org

All of these individuals are located in Bulfinch 126 at 55 Fruit Street. The 2014 Benefits Guide for faculty can be found [[http://orientation.massgeneral.org/physicianorientation/pdf/mgpoguide.pdf|here]].


== Parental Leave, etc. ==
=== Leave Policy ===
For a description of the different kinds of Leaves of Absence at MGB and a link to the paperwork necessary to fill out for a leave of absence, go here:
https://partnershealthcarehr.service-now.com/hrportal?id=ph_kb_article&sys_id=dcee8bc9db859490c634591e5e961917

Effective January 1, 2021, there is a new family and medical leave policy (MAPFML) which changes how leave is paid for and is documented here:
https://partnershealthcarehr.service-now.com/hrportal?id=ph_kb_article&sys_id=4718ee7cdb771c90121625e5ca961920

The FMLA federal policy says you may take up to 12 weeks of (unpaid) parental leave and your employer must hold your position or one equal to it for you during that time. This applies employees who have been here for at least a year:
https://www.dol.gov/agencies/whd/fmla/employee-guide

The Massachusetts Parental Leave Act (MPLA formerly MMLA) says employers must provide 8 weeks of (unpaid) parental leave to employees who have been here for 3 months:
https://www.mass.gov/service-details/parental-leave-in-massachusetts

 * The 8 weeks and 12 weeks mentioned above are done concurrently (i.e. it is not 8 + 12 weeks but rather 12 weeks maximum).
 * The FMLA and MPLA policies above only guarantee you time for parental leave and job security. They do not guarantee payment during parental leave. The new MAPFML policy seems to guarantee paid parental leave. MGB already allowed for paid leave prior to this policy but it was not guaranteed if you did not have enough vacation or sick leave stored up. 
 * Weekly-paid employees can use a combination of ET & ESL to get paid during their parental leave or a combination of ET and payment from the new MAPFML short term disability (STD) funds. Up to 3 months of leave can be paid depending on amounts of ET, ESL, or STD accrued. 
 * Faculty and postdocs are paid for 2 months of parental leave as part of their benefits. A 3rd month of leave can be requested (and requires additional paperwork via Monica Langone, the Martinos Center Administrative Director), however, NIH funds cannot be used to pay for the 3rd month. Hospital or sundry funds need to be requested. 


Here is information about parental leave, specific to postdocs:
https://www.massgeneral.org/faculty-development/offices/pdd/leaves-of-absence

and the "Parental Leave Policy" section of the 2019 Faculty Resource guide breaks it down nicely for faculty and postdocs:
https://facultydevelopment.massgeneral.org/cfd/pdf/20191016NewFacultyOrientation/FRG4A-ProfBenefits.pdf 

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

== Harry Orf's advice ==
Today I went to the Research Council meeting to hear Dr. Orf's talk called "10 things MGH Researchers should know but don't". It's actually a list of 14 things which I've summarized below:

1. Make the MGH Research Intranet page your homepage because you can find many answers to your questions here, says Dr. Orf:
http://mghresearch.partners.org/

 1a. You will find a link on there to "Find a Researcher". You can search by any keyword you'd like and find researchers who are associated with that keyword. There is some way to get yourself in this database but I can't find it...Seems like you can at least email findaresearcher@partners.org and tell them you are not in it.

2. Visit the ECOR website to access COS PIVOT in order to learn about funding in an area you are interested in:
http://ecor.mgh.harvard.edu/Default.aspx?node_id=345

3. Use Research Navigator. It looks like an aggregate of important links and is customizable. You can combine a couple of different tasks (like Insight and InfoEd) all into this one space:

https://login.microsoftonline.com/login.srf?wa=wsignin1.0&rpsnv=3&ct=1412620317&rver=6.1.6206.0&wp=MBI&wreply=https%3A%2F%2Fpartnershealthcare.sharepoint.com%2F_forms%2Fdefault.aspx&lc=1033&id=500046

you will have to enter your partners username followed by @partners.org and then before entering a password, it will take you to the Partners website where you enter just your username (again but without the @partners.org) and then your password.

4. Read the weekly MGH Research Newsletter that gets emailed out once a week. You can subscribe to these here:
researchlistweb.partners.org/list/w/mgh/subscribe_mgh_research.aspx

5. Send suggestions to Dr. Orf and his team through the CROI "suggestion box":
http://mghresearch.partners.org/ResearchMgmt/CROI.aspx

They do read these suggestions and implement them. You can even see other people's suggestions and their status. I think this is a great way to get the concerns of our research community heard.

6. Use the Center for Faculty Development website to learn about career development opportunities and to get access to the Faculty resource guide:
http://www2.massgeneral.org/facultydevelopment/
http://www2.massgeneral.org/facultydevelopment/cfd/pdf/2013FacultyResourceGuide.pdf

7. Learn about the MGH Cores and services provided by each:
http://mghresearch.partners.org/ResearchMgmt/ResearchCores.aspx

8. Research space & Equipment: How to get it, what to do with it.
http://mghresearch.partners.org/ResearchMgmt/SpaceManagement.aspx

The first link on that page is a list of equipment that is free or for sale to the MGH community. You can also post things you are in need of.

9. Philanthropy & Development - I missed what he said about this.

10. Get your work known! Email Sue McGreevey about your publications to get that info publicized.
Sue McGreevey 	Manager, Science & Research Communications
(617) 724-2764 	smcgreevey@partners.org

Here is where he began to speed up & not explain much because he was out of time so I have no details on this but figured I'd put them here so you saw the entire list:

11. Partners Innovation
12. Interactions with Industry
13. Curious about Clinical Research
14. Get visible and get involved. Attend MGH Research Council meetings! (Lunch is included!)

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

Dylan Tisdall and Martin Reuter have given presentations to explain the U.S. tax protocol to those who are new to it. They are not tax experts, however, they have shared their experiences as a starting point for someone looking to get more information on the process. The slides for this talk can be found here [[attachment:Taxes.pdf]].

The Partners International Office provides more tax information and resources on their website: http://pips.partners.org/life-in-the-united-states/banking-and-taxes/taxes.aspx. This page is good to visit, especially if you're a new employee and started your job towards the end of the tax year for which you are filing. If you spent less than 183 days in the US during the tax year for which you are filing, you should file as a non-resident and the link above has information on how to access free filing software for non-residents.

For international researchers coming on a J visa:

Basically most countries have a [[https://www.irs.gov/publications/p901/|tax treaty]] with the US to avoid double taxation. These treaties usually allow researchers and teachers to not pay tax in the US for a short stay (usually a period of two years counted from the day they enter the US on their visa). Note, that taxes must be paid in the home country during that time, so it is not for avoiding tax, just determining where to pay. Still this is nice, as some countries don't tax special types of income, e.g. fellowships (income code 15). If you are here on a fellowship, you can tax that in your home country, where it might be tax free. Fellowships are usually not tax free in the US. If you get regular income, on the other hand, it may even be more expensive to pay tax in your home country than in the US. That all depends on the tax status and on potential dependents (e.g. filing jointly with a spouse, which you may be able to do in your home country, but not in the US as a non-resident tax payer).

So it is important to know as what you are filing tax, either "non-resident for tax purposes" or "resident for tax purposes". This is usually determined by the [[https://www.irs.gov/Individuals/International-Taxpayers/Substantial-Presence-Test|substantial presence test]] (for the federal tax). But as a temporary [[https://www.irs.gov/Individuals/International-Taxpayers/Exempt-Individuals-Teachers-and-Trainees|teacher/trainee]] (also researcher) on a J or Q visa you are exempt from this presence test for the first 2 calendar(!) years (and must additionally file Form 8843, note, there are exceptions if you have been in the US before the start of your J ). That means if you are arriving, let's say, in December 2016 you will be non-resident for tax purposed in 2016 and 2017 and need to file the appropriate forms. In 2018 you would be tax resident in the US for federal taxes and need to use other forms. As US tax resident you need to file on your world income, you can file jointly with a spouse and can use tax treaties only in special cases ("saving clause"). Also note, that your bank at home (and also in the US) wants to know your tax status in the US. You have to fill out either W9 (resident for tax purposes = "US person") or W8-BEN (non-resident for tax purposes). There you can claim the paragraph of the tax treaty that you use.

If you have a securities/bonds account in your home country: Some banks in your home country may freeze your stock and bonds accounts as soon as you become US tax resident to avoid the complicated process of dealing with the IRS. Maybe switch to a bank at home that works with US-Persons if you have a securities/stock account, before you become a US tax resident (for federal tax). It may also make sense to sell everything end of the year as non-resident, then buy everything January 1st the year you become tax resident. This will avoid paying tax on any virtual gain of a stock caused by currency variations (as you have to compute any gain as the difference between sell and buy in dollar amounts).

Finally, in the US you file two tax returns, federal and state. State laws differ from each other and from federal. So in MA you are resident for tax purposed already in the second year, or even in the first (part-year-resident) if you stayed here more than 183 days! Luckily [[http://www.mass.gov/dor/individuals/filing-and-payment-information/guide-to-personal-income-tax/massachusetts-income/income-that-is-reported-and-then-taken-out-on-sched-y.html|income excluded]] due to a US tax treaty are also excluded in MA.

This is no legal advice and supposed only as a starting point for you to understand the tax system. Each individual case may be different and you need to inform yourself independently.  [[https://www.irs.gov/uac/About-Publication-519|IRS Publication 519]] has also lot's of useful info.

== Travel Safety ==
Get tips before your trip and alerts during your trip through MGH: http://intranet.massgeneral.org/id/travelsafe/

== Ergonomics ==
Anastasia Yendiki is a Partners certified ergonomics coach. Please see her if you have any pain or discomfort that you think is associated with how you use your workstation. The Haworth desk chair that most of us have has many degrees of freedom so it can most likely be adjusted to fit you, but it's unlikely that it's adjusted perfectly for you just the way you found it. Small changes can make a lot of difference if you're sitting at your desk for several hours every day.

Partners ergonomics also has a lot of useful info on their site, including a self-assessment questionnaire ("assess your workstation" on the blue side bar on the left):

 . http://pulse.partners.org/Ergonomics/ErgoHome.html


= Tips For International Employees =

== Moving In ==

Be cautious when searching for housing, if you find a place on sites such as craigslist, you should either view the house before or send someone you know to view it for you. Do not pay deposits before you are sure about the validity of the apartment and landlord. In some instances, it may be worthwhile to rent a short-stay AirBnb to give yourself time to view multiple housing options first. Other temporary housing options are listed on the [[LcnNewMember]] wiki page. Ensure that you use Google Maps to verify how long your commute to work will be by whichever mode of transport you plan to use (driving, cycling, public transport). Rental prices for current lab members range between $500 - $900 per month for single bedrooms in a shared apartment. 

Other housing options include:

You can find a room / apartment via
- MIT Euroclub http://euroclub.mit.edu/ has info on activities and a housing list http://euroclub.mit.edu/marketplace/1
- MIT housing http://housing.mit.edu/ is good but for some stuff but you might need an MIT id
- Harvard Housing http://www.huhousing.harvard.edu/HarvardUniversityHousing/index.aspx
- craigslist http://boston.craigslist.org/ but don't put down money unless you have seen the place (or someone you know has seen the place).
- AirBnb sometimes offers discounts to renters who will stay for a few months at a time but there is a limit to the length of lease the AirBnb host can provide

When it comes time to buy home supplies, a good idea is to order the essentials on Amazon and have it shipped to your new home to avoid having to move the items yourself. Alternatively, stores such as Target have an online site with very reasonable prices for home-ware and bedding which can also be shipped to your address. If you intend to go shopping yourself, you could rent a Zipcar by the hour to cart the items yourself. MGH employees benefit from zipcar discounts with $0 joining fee (See [[http://healthcare.partners.org/streaming/MGH/PoliceAndSecurity/MGH_ZipcarDiscount_for_Employees.pdf|this]] PDF for information). At certain times of the year, especially towards the end of August, as many students move around, you will find numerous home items dumped on the sidewalks which you might be interested in and it is totally acceptable to help yourself to these items! They would be removed by garbage collectors within a few days. Other second-hand items can be sourced at: http://boston.craigslist.org/


== Getting a Bank Account ==

Despite what you may hear, many banks do allow you to open a bank account without having a Social Security Number yet! TD Bank, Bank of America and Citizens Banks definitely have checking accounts and savings accounts that you can get straight away. All you need to open a bank account with any of these banks is your passport with the US Visa on which you are travelling, and some of the supplementary VISA documents which you have such as I-9's and DS2019's. On each bank's website, navigate to the account you're interested in opening and search for required documents to prepare before you go in-person to set up your account. You will get an account on the same day as well as a card which you can use straight away. This is good to get done early so that you can update your payment details to your MGH profile and receive direct deposits from payroll as soon as possible. For your first week or two, you will likely receive your paycheck in the mail. With Bank of America, you can deposit the check by taking pictures of the front and back within the Bank of America app. Funds typically take 3 - 10 business days to reflect in your account. TD Bank generously grants about $100 of the deposited amount into your account immediately to help tide you over until the funds clear. 

Make sure to understand the maintenance fee charges of whichever bank you choose. Bank of America checking account is free provided a direct deposit such as the one you will receive from payroll is deposited each month into the account. This is great unless you wanted to keep an American account once you leave the country in which case the direct deposits will cease. TD bank checking account requires only a minimum daily balance of $100 in the account for the monthly maintenance fee to be waived.

Tips from some internationl lab members:

Harvard University Employees Credit Union which has a tiny branch right in our building(https://www.huecu.org/)

How to transfer money from your country to the US:

Some banks work together (e.g. Bank of America and Deutsche Bank) so I could withdraw money here directly from my german account w/o any fees.

Some european banks (e.g. in Germany comdirect) offer credit cards that can be used to withdraw money without fees anywhere in the world (even more flexible but does not work the other way around, to get money from your US account).

Regarding the money transfer from France, BNP Paribas has the same agreement with Bank of America. You can use a BoA ATM with your BNP debit card to withdraw money with no fees.

== Getting a Social Security Number ==

This sounds daunting but the experience is pretty seamless really! First, you want to download the "Applying for Social Security Form" from step 2 on this webpage: https://www.ssa.gov/ssnumber/. Read carefully to see which documents you require, take more than enough as the key here is that the same document cannot be used to prove two separate things for example: you passport could be used to prove your identity, but then you need a separate document to prove your signature and a separate document to prove your date of birth! Even if your passport contains all this information, it can only be used to prove one thing about you. Print out the form and fill it in with blue ink. Then, plan to be at the social security building (conveniently just a few blocks from North Station) 30 minutes before the doors open. You will go through security in the building and turn immediately right, staying on the first floor. People start to line up there at least 30 minutes before the doors open, but there are multiple counters inside so if you're early, you'll be one of the first people served. You will hand over your signed form and documents at the counter, the whole exchange should be at most 5 minutes if you have all the right documents. The card itself will be mailed to your home address, the important thing is that your name is on the mailbox outside, otherwise the postman is not allowed to deposit your mail!! Once you recieve the card, sign it, memorize the number and bury the card somewhere safe. Read up on Social Security Number safety measures, you should never give this number out especially over emails/text.

== Getting a Credit Card ==

You may find it easier to apply for a credit card with the bank that you chose to open a checking account with. Another great option (especially for those new to building credit scores) is to apply for a card through DISCOVER. For this, you will need a Social Security Number but the process is very quick to apply, all online and you will receive your card within a few working days. They offer very good deals to get people started with building their credit scores such as a 0% APR for the first year. Most contracts in the US such as a cell phone contract require a credit check and the US is fairly picky about which countries credit scores are valid, so you may find you need to start over again anyway. Canadian credit scores seem to be accepted here though.

= NIH Public Access Policy =
Dumping this info here, but should come back and clean it up (AS):

* NIH-funded research papers need to be made publicly available in PMC
* papers that are concerned: accepted after April 7, 2008; peer-reviewed; 
(partially) funded by an NIH grant
* peer-reviewed copy of the final manuscript must be deposited to PMC upon 
acceptance

Public Access Policy explanation:
http://publicaccess.nih.gov/submit_process.htm

Note, PubMed and PubMedCentral (PMC) are not the same!

MyNCBI/MyBibliography must be used to enter papers onto progress reports. 
If you do not already have an account, create one.

NIHMS Manuscript Submission Utility: http://nihms.nih.gov/help

Depending on the publisher / journal you might or might not have to do the 
submission on your own. Here is an explanation if the four catagories:
http://publicaccess.nih.gov/submit_process.htm

Based upon the below
http://publicaccess.nih.gov/determine_applicability.htm
I do not think that we have to worry about conference papers. The 
proceedings have an ISBN and not an ISSN number.


I would still check the list of publishers and whether your papers are compliant. There have been cases where the publisher should have submitted a paper but it did not. It is your responsibility to check.

So basically, you should be able to find your paper at: www.ncbi.nlm.nih.gov/pmc

NIH contacts you and then you’ll need to make an eRA account. Then you can login and check the status of the submission by choosing “NIH & eRA Commons” at: www.nihms.nih.gov/db/sub.cgi

Background:  In 2008, the NIH issued the Public Access Policy which requires that all NIH funded Investigators to submit an electronic version of their final peer-reviewed manuscript to PubMed (citation only) and PubMed Central (full text of peer-reviewed manuscript accepted for publication).  Now, all non-competing awards with a start date of July 1, 2013 or later will face processing delays if the Investigator is not in compliance with the Public Access Policy.  More info here: http://mghresearch.partners.org/Research_Compliance/PublicAccessPolicyHm.aspx

What do I need to do?
You should review the list of noncompliant publications attached to this email.  If you believe that the publications do not fall under the NIH Public Access Policy, or they are mistakenly listed as noncompliant, review the information here:http://mghresearch.partners.org/Research_Compliance/documents/PAPolicyExemptMistake2013
 
Otherwise, the links below will show you how to bring your publications into compliance with the Public Access Policy. 
1)  Map your eRA Commons account to your MyNCBI account (if you have not previously done this)
https://hmscholar.countway.harvard.edu/tutorials/HelpeRACommonsMyNCBI.pdf
2)  Ensure all NIH-supported manuscripts for which you are a First or Corresponding Author have been deposited in PubMed Central and that you've made the necessary approvals via NIHMS in order to generate the PMCID
https://hmscholar.countway.harvard.edu/tutorials/HMscholarNIHGuide_FINAL.pdf
https://hmscholar.countway.harvard.edu/tutorials/NIHMS_Status_workflows.pdf
3)  Reach out and encourage the authors of any manuscripts, which acknowledge your NIH funding, to deposit the manuscripts into PubMed Central or finish the approval process in NIHMS
https://hmscholar.countway.harvard.edu/tutorials/NIHMS_Status_workflows.pdf
https://hmscholar.countway.harvard.edu/tutorials/PI_to_Author.docx
4)  Add citations or attach grant numbers to citations in your MyNCBI Bibliography
http://www.ncbi.nlm.nih.gov/books/NBK53595/#mybibliography.Managing_Compliance_to_th
 
How do I make sure I'm in compliance going forward?
Any time you are an author on a manuscript, work with the journal and other authors to be sure that the manuscript is deposited into PubMed Central.  More info here:  http://publicaccess.nih.gov/submit_process.htm  Also, any time you ask a colleague to acknowledge your NIH award in their article, you must ask that they also submit their manuscript to PubMed Central.
