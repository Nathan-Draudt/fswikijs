#acl BirnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Functional-Localizer-Scans.aspx
----
<<BR>>
<<BR>>


= Functional Localizer Scans =
''This page is readable only by those in the BirnGroup.''

'''Index'''
<<TableOfContents>>

== Data Location ==
{{{
/autofs/space/old_stinky_data/amaebi/16/users/function_structure
}}}

== THINGS TO BRING TO SCAN ==
a. laptop and power cord (in top desk drawer by xrt)<<BR>>
b. lab notebook<<BR>>
c. BIRN consent form(maybe), payment form, metal screen<<BR>>
     *if subject is a rescan there is no second consent form needed.<<BR>>

== WITH THE SUBJECT ==
a. fill out consent form (after the scan have Randy Gollub sign consent)<<BR>>
b. have them fill in payment form (after the scan keep a copy of this form and submit original to Janice)<<BR>>
c. go through metal screen (make a copy of this and submit original to Bay3 form folder)<<BR>>
d. describe the tasks:<<BR>>

''There will be four different functional tasks.  The first one you will see a presentation of images, different scenes, faces, body parts and  objects.  There are also some images that are scrambled.  When you see one image that is identical to the one immediately before it you should hit the response button on the button box.  Some of these images will be moving in from the side of the screen to the center, and some images will remain stationary in the center of the screen.  We will repeat this task a total of 4 times, each trial is about 4 minutes.  In the second task you will see a series of round checkerboard patterns flash on the screen.  You will be asked to tap the button each time you see a checkerboard.  There will be periods with no checker board patterns, and during this time there is no response.  We will do this task a total of four times, each trial is about 4 minutes.  In the third task you will be asked to focus on a central point while checkerboard patterns flash in horizontal and vertical patterns around that point.  You won't have to respond for this one, just focus on the center point.  We will do this task a total of four times, each trial is about 4 minutes.  The last task is just a rest scan, and you will be fixating on the center point, and no task will be going on.  I will remind you of these directions again before each task.''<<BR>>

e. have the subject change.<<BR>>

'''Log in now to Bay 3, under Bruce's SEQ grant'''

== SET UP THE ROOM ==

a. put sheet on bed and pillowcase on the pillow <<BR>>
b. Set up with 12-channel head coil<<BR>>
c. get the subject a pair of ear plugs<<BR>>
c. button box (regular one)<<BR>>
d. turn on projector and ensure screen is in place<<BR>>
e. if subject needs glasses put together a pair of MR-safe glasses<<BR>>

== LAPTOP SETUP ==
a. plug it in to power and turn it on - boot it to windows (this questions pops up really quick so be ready for it) and choose physical machine.  Log in to jpacheco (password jpacheco1234) <<BR>>
b. plug in "laptop monitor cord" from the wall (only fits in one place)<<BR>>
c. To get the monitor to display you may need to hit function F8 on keyboard (maybe twice) screen to show laptop display.  On bay 3 (as of 5/2007) you may not get the display to appear on the monitor in the console room <<BR>>
d. plug "button box cord" from wall to laptop (a USB connection)<<BR>>
e. ensure that the desktop background is projected properly onto the screen, and that the subject can see it<<BR>>
f. align the subject and send them in<<BR>>

'''PROTOCOL IS FOUND UNDER INVESTIGATORS/Fischl/func_vb13_12channel'''

== Scans ==
=== localizers and AAScout ===
1. localizer <<BR>>
2. AAScout<<BR>>
 *Run these scans  wait for AAScout to reconstruct before moving on.
=== mprage and field map ===
3. tfl_mgh_multiecho_good<<BR>>
4. field_mapping<<BR>>
 *Ensure that the field map shim box includes all of cortex, move box up, if needed cut off some cerebellum.  If you manually align this box, you will need to copy these parameters for ALL other functional scans.
=== Visual one-back Task ===
5. ge_func_vnback_3mm<<BR>>
 *We will collect 4 acquisitions<<BR>>
 *Subject is to hit the button when two pictures in a row match.  Remind them of the directions fully now, and then a little reminder before each subsequent run.<<BR>>
a. IF YOU MOVED THE FIELD MAP COPY PARAMETERS - double click this functional scan.  Click once (to highlight) field map, and then right click.  Select ''Copy Parameters'' and then select ''Center of Slices and Sat regions''
b. open this scan series to the continuation window but DO NOT HIT CONTINUE. <<BR>>
==== ON THE LAPTOP ====
b. open the Command Prompt program (shortcut icon is in the Functional Tasks folder on the left side of the desktop).  A black window will pop up with a command prompt, defaulting in the directory C:\Documents and Settings\jpacheco<<BR>>
c. type the command: cd c:\python24<<BR>>
d. type the command: python c:\python24\1back\fsbos.py s <subjid> a 1 m 0 c 0 d stims (now a Vision-Egg window will open)<<BR>>
e. make sure that fullscreen is selected and that the resolution is set to 1024x768 (Window width [pixels] 1024 and window height [pixels] 768) and say ok - A gray screen will appear and say Waiting for trigger<<BR>>
==== ON THE SCANNER ====
f. make sure the trigger switch is flipped up to ON<<BR>>
g. Hit Continue on scanner computer.<<BR>>
h. scan will start and task will start in 16 seconds or so.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>
==== ON THE LAPTOP ====
a. in the black command prompt window type: python c:\python24\1back\fsbos.py s <subjid> a 2 m 1 c 1 d stims<<BR>>
b. say ok, and gray screen with Waiting for Trigger appears<<BR>>
c. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
d. Hit Continue and scan will start.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>
==== ON THE LAPTOP ====
a. in the black command prompt window type: python c:\python24\1back\fsbos.py s <subjid> a 3 m 0 c 2 d stims<<BR>>
b. say ok, and gray screen with Waiting for Trigger appears<<BR>>
c. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
d. Hit Continue and scan will start.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>
==== ON THE LAPTOP ====
a. in the black command prompt window type: python c:\python24\1back\fsbos.py s <subjid> a 4 m 1 c 3 d stims<<BR>>
b. say ok, and gray screen with Waiting for Trigger appears<<BR>>
c. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
d. Hit Continue and scan will start.<<BR>>

'''This was the last acquisition, flip the trigger switch down to OFF, and when scan is over hit SKIP.'''<<BR>>
=== fBIRN Sensorimotor ===
6. ge_func_fBIRN_3mm<<BR>>
 *We will collect 4 acquisitions<<BR>>
 *Subject will need to tap the button every time they see a checker board flash on the screen. Remind the subject of these directions now.<<BR>>
a. IF YOU MOVED THE FIELD MAP COPY PARAMETERS - double click this functional scan.  Click once (to highlight) field map, and then right click.  Select ''Copy Parameters'' and then select ''Center of Slices and Sat regions''<<BR>>
b. open this scan series to the continuation window but DO NOT HIT CONTINUE. <<BR>>
==== ON THE LAPTOP ====
c. Click on the Shortcut to SensoryMotorTask_ver100404 icon.  This will open eprime.<<BR>>
d. Click the purple running man icon at the top on the window.<<BR>>
e. Set the subjects ID #, the session is 1 (or run #).<<BR>>
f. Select scan start<<BR>>
g. Select SRBox line 5<<BR>>
h. Say OK.<<BR>>
==== ON THE SCANNER ====
i. make sure the trigger switch is flipped up to ON<<BR>>
j. Hit Continue on scanner computer.<<BR>>
k. scan will start and task will start in 16 seconds or so.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>
==== ON THE LAPTOP ====
a. Click the purple running man icon at the top on the window.<<BR>>
b. Set the subjects ID #, the session is 2 (or run #).<<BR>>
c. Select scan start<<BR>>
d. Select SRBox line 5<<BR>>
e. Say OK.<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue and scan will start.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>

==== ON THE LAPTOP ====
a. Click the purple running man icon at the top on the window.<<BR>>
b. Set the subjects ID #, the session is 3 (or run #).<<BR>>
c. Select scan start<<BR>>
d. Select SRBox line 5<<BR>>
e. Say OK.<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue and scan will start.<<BR>>

==== ON THE LAPTOP ====
a. Click the purple running man icon at the top on the window.<<BR>>
b. Set the subjects ID #, the session is 4 (or run #).<<BR>>
c. Select scan start<<BR>>
d. Select SRBox line 5<<BR>>
e. Say OK.<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue and scan will start.<<BR>>

'''This was the last acquisition, flip the trigger switch down to OFF, and when scan is over hit SKIP.'''<<BR>>


=== Meridian Mapping ===
7. ge_func_meridian_3mm<<BR>>
 *We will collect 4 acquisitions<<BR>>
 *Subject is to focus on the center dot, there is no motor response.  Remind subject of these directions now.<<BR>>
a. IF YOU MOVED THE FIELD MAP COPY PARAMETERS - double click this functional scan.  Click once (to highlight) field map, and then right click.  Select ''Copy Parameters'' and then select ''Center of Slices and Sat regions''<<BR>>
b. open this scan series to the continuation window but DO NOT HIT CONTINUE. <<BR>>
==== ON THE LAPTOP ====
c. Click on the icon Shortcut to RetMapping in the Functional Tasks folder and then say OK.<<BR>>
d. Enter the initials FL in the initials box, and the subject number in the ID Box.  Enter 1 into the run box.<<BR>>
e. Click ADVANCED<<BR>>
f. Under Mapping Technique make sure Meridian is checked<<BR>>
g. Under Timing Attributes make sure seconds per rotation is set to 15, Number of Cycles is set to 8, and that TR is set to 3000ms.<<BR>>
h. OK out of everything and you will see a gray spot on the screen<<BR>>
==== ON THE SCANNER ====
i. make sure the trigger switch is ON<<BR>>
j. Hit Continue on scanner computer.<<BR>>
k. scan will start and task will start in 16 seconds or so.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''
==== ON THE LAPTOP ====
a. Enter the initials FL in the initials box, and the subject number in the ID Box.  Enter 2 into the run box.<<BR>>
b. Click ADVANCED<<BR>>
c Under Mapping Technique make sure Meridian is checked<<BR>>
d. Under Timing Attributes make sure seconds per rotation is set to 15, Number of Cycles is set to 8, and that TR is set to 3000ms.<<BR>>
e. OK out of everything and you will see a gray spot on the screen<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue on scanner computer.<<BR>>
h. scan will start and task will start in 16 seconds or so.<<BR>>

'''after scan is over, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>

==== ON THE LAPTOP ====
a. Enter the initials FL in the initials box, and the subject number in the ID Box.  Enter 3 into the run box.<<BR>>
b. Click ADVANCED<<BR>>
c Under Mapping Technique make sure Meridian is checked<<BR>>
d. Under Timing Attributes make sure seconds per rotation is set to 15, Number of Cycles is set to 8, and that TR is set to 3000ms.<<BR>>
e. OK out of everything and you will see a gray spot on the screen<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue on scanner computer.<<BR>>
h. scan will start and task will start in 16 seconds or so.<<BR>>

'''after scan, continuation screen back up.  DO NOT HIT CONTINUE'''<<BR>>

==== ON THE LAPTOP ====
a. Enter the initials FL in the initials box, and the subject number in the ID Box.  Enter 4 into the run box.<<BR>>
b. Click ADVANCED<<BR>>
c Under Mapping Technique make sure Meridian is checked<<BR>>
d. Under Timing Attributes make sure seconds per rotation is set to 15, Number of Cycles is set to 8, and that TR is set to 3000ms.<<BR>>
e. OK out of everything and you will see a gray spot on the screen<<BR>>
f. Check with subject, remind the rules, and when ready<<BR>>
==== ON THE SCANNER ====
g. Hit Continue on scanner computer.<<BR>>
h. scan will start and task will start in 16 seconds or so.<<BR>>

'''This was the last acquisition, flip the trigger switch down to OFF, and when scan is over hit SKIP.'''<<BR>>


=== Rest Scan ===
 *We will collect 4 acquisitions, no need for any trigger.
 *The subject is just asked to fixate on the center dot.  No response required.
a. IF YOU MOVED THE FIELD MAP COPY PARAMETERS - double click this functional scan.  Click once (to highlight) field map, and then right click.  Select ''Copy Parameters'' and then select ''Center of Slices and Sat regions''<<BR>>
b. open this scan series, ge_func_restscan_3mm, to the continuation window but DO NOT HIT CONTINUE. 
==== ON THE LAPTOP ====
c. Click on the icon Shortcut to RetMapping in the Functional Tasks folder and then say OK.
d. Enter the initials FL in the initials box, and the subject number in the ID Box.  Enter 8 into the run box.
e. OK out of everything and you will see a gray spot on the screen
 *Don't hit any keys on the laptop during these acquisitions or the meridian scan will start and you don't want to do that!
==== ON THE SCANNER ====
f. Hit Continue on scanner computer.
g. scan will start and you can just leave this spot up for the entire 4 acquisitions.

'''after scan is over, continuation screen back up.  Hit Continue until youve run this one 4 times.'''

Now the functional scan is over.  Pull the subject out and push the data to bourget.

== AFTER THE SCAN ==
Once the scans are on the transfer space copy them to the dicom directory and then unpack the scans properly.  Be sure to appropriately label any runs as BAD (if they were) and add the .rlf and .par files to the correct runs.
