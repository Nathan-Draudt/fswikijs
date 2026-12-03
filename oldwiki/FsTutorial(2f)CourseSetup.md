#acl LcnGroup:read,write,delete,revert All:

== FreeSurfer Course Setup ==
Notes on how to do the physical setup of the computers and stuff for the course.  Also see [[FreesurferCourseAdminNotes]]

<<TableOfContents>>

=== Prep ===
 * Equipment for the course is found in the 'Savoy' locker located in South Central or in the 2nd floor storage closet past the brainmap room.  Stacey has a key, and so does 'nrmhelp', and Nick to the 'Savoy' locker.  Maritza and Louis have keys to the 2nd floor storage closet.  Get the keys on Friday if setting up on the weekend!  MGH Security can open the doors to Conference Room A(CNY 149) if using that room. D1 in building 114 has no locks
 * Equipment consists of:
  * 4-5 boxes of laptops, 19 laptops in total, each with a power-supply, and mouse (plus USB hard disk if old setup).
    * Laptops nmrclass7-18, external hard-disks, mice, power-supplies and wireless router are kept in the 'Savoy' cabinet in south central.
    * Laptops nmrclass 19-27 are found in the storage closet at the end of the 2nd floor hall past the brain map room (these laptops are 'owned' and maintained by the Fischl group, while Stacey maintains the laptops7-18, which are 'owned' by R. Savoy).
  * box of ethernet cables, and white wireless router box, and 8 port switch, and 5 and 4 port ethernet hubs.
  * box containing two 24 port ethernet switches, and 'suez': the mac mini for streaming data.
  * box of power cables and outlet strips (note: there are some extra surge protector strips at nicks desk).

=== Room Setup ===
 *If there are 30 tables, there should be 6 rows of 5 tables with an aisle going from the back of the room to the front (3 tables together on one side, 2 tables together on the other side). If there are not 30 tables, will have to sit 4 people around some of the biggest tables. 
 *The back wall should be lined with chairs for auditors (should fit 15 chairs)
 *The left side of the room (if facing the front), by the windows, should be lined with chairs for faculty (should fit 14 chairs)
##One table and 3 chairs goes out in the hallway for the registration desk. If we don't have a table to spare, Allison can bring one from home.

See diagrams:

Course set up<<BR>><<BR>>
{{attachment:D1_setup_fs_course.jpg||height="500",width="400"}}

Alternate set up if not enough tables<<BR>><<BR>>
{{attachment:D1_alternate_setup.jpeg||height="500",width="400"}}


=== Computer Set Up ===
 * Setup occurs in five phases (power, network and laptop phases can conducted in parallel), described below:
  * '''Power setup'''
   * in room D1, the 'center' of power is a set of plugs under a floor panel in the middle of the room.  The Partners ethernet plugs are along the right side of the room (opposite windows).
      * in conference room A, the 'center' of power and network setup is the outlets by the front window, connect two power strips to each plug, as lots of outlets will be needed.
   * run the long grey power cables (the ones with extra outlets) to the end of each row of tables
   * put a power strip in the middle of each row of tables
   * connect the laptop power supplies, one at each table, to the power strips
   * ad hoc as needed to get power all around the room, being sure to leave open outlets on the power strips for people to connect their own power needs.
  * '''Wired Network setup'''
   * there are two Mac Mini servers (Gust & Haze), with two ethernet ports (on-board and USB-dongle).  
   * each server is connected to a 24 port GB switch via the on-board ethernet port.  
   * each server is connected to a Partners wall ethernet port via the USB-dongle ethernet part.
   * run ethernet cabling from the switches to each laptop location, splitting the room up left-right or front-back so that each switch is dedicated to one side of the room
   * course attendees can use the Partners guest wireless to get internet access on their personal devices.  There won't be additional ethernet plugs per table, just one per course laptop
  * '''Laptop setup'''
   * each table gets one laptop, with a mouse and powercord
  * '''Straighten-up'''
   * using the binder clips, clip the power and ethernet cables to the bottom of the top of the table, to keep this stuff off the floor and to prevent leg and foot tangling
   * the laptop power supplies have rubber banding that can be used to attach to table legs.  Use duct tape or special plastic wrap to cover any power or network cables along the floor
  * '''Testing'''
   * power-on all laptops, make sure its getting power from the charger and not the laptop battery (easy to miss that a strip is turned off) 
   * login, and make sure the course homepage can be accessed
   * each laptop should have:
     * a Firefox shortcut on the desktop which when opened goes to FsTutorial
     * a Terminal shortcut on the desktop which when opened goes to /home/nmrclass
       * after verifying this location, delete the 'practice' dir if it exists (for the Unix Tutorial)
             {{{rm  -rf  practice}}}
   * patch laptops with updates, if necessary
   * For each laptop, look in the home dir for a directory called 'practice'. If it is there do [[[rm -rf practice]]]. This is there from the last course's unix tutorial and needs to be removed for students to do the unix tutorial in this course. Not all the laptops will have this.
   * Test that all visualization tools and major commands work:

{{{
cd $SUBJECTS_DIR

tkmedit bert norm.mgz \
  -segmentation aseg.mgz $FREESURFER_HOME/FreeSurferColorLUT.txt \
  -surfs

freeview -v $FREESURFER_HOME/subjects/bert/mri/norm.mgz -v $FREESURFER_HOME/subjects/bert/mri/aseg.mgz:colormap=lut -f $FREESURFER_HOME/subjects/bert/surf/rh.pial

cd $SUBJECTS_DIR/bert/surf
tksurfer bert rh inflated -curv -aparc

cd $SUBJECTS_DIR/group_analysis_tutorial
setenv SUBJECTS_DIR $PWD
qdec --table qdec/qdec.table.dat

cd $FSFTUTDIR
setenv SUBJECTS_DIR $PWD
cd $FSFTUTDIR/fb1-analysis-study
tkmedit-sess -s mgh-101.1 -a sm-gamma-fwhm5 -c odd-v-0 -aparc+aseg
tksurfer-sess -s mgh-101.1 -a sm-gamma-fwhm5 -c odd-v-0 -hemi lh

cd $FSFTUTDIR/fb1-preproc-study
tkregister-sess -s mgh-101.1 -regheader

matlab

cd $FSFTUTDIR/fb1-preproc-study
mkanalysis-sess -gui
}}}

    *The prior command listing executes each of the binaries used in the [[Tutorials|tutorials]]: tkmedit, tksurfer, qdec, and a matlab gui script, and for each, it loads different combinations of tutorial data.  Upon loaded each app, click a few buttons to make sure overlays and such work.  In qdec, you will want to run an analysis (select 'age' in the 'Design' tab, then press 'Analyze', wait, then select a scalar for display in the 'Display' tab).

=== Administrative Setup ===
 *bring over course books, receipts, certificates, name tags, pens, shuttle schedules, maps, menus, and participant checklist for registration table
 *put up signs directing people to the course: at entrance of 114 and in parking garage
 *put up foam course signs on easels 
 *Test projector, laser pointers
 *On whiteboard, write login and password info 

 *On morning of 1st day:
  *Remind security we are having a course so they know to expect people and where to direct them
  *Turn on projector (PC4 if in Conf room a, bldg 149) and turn up volume so it's 3/4 of the way to the right
  *Check sound from back of room
  *turn on laptops; bring up fstutorial wiki page
  *open terminal window and do pwd to make sure location is /home/nmrclass;  if not cd to that directory and leave that terminal open
  *Put reprints on registration table once registration is over
  *keep extra cutlery & napkins from breakfast for afternoon snacks
 
 *By afternoon coffee:
  *put out snacks

 *By lunch on last day:
  *put up taxi numbers
  *put out box to collect unwanted name tags
  *set up certificates on table outside of conference room in alphabetical order with A-F, G-Q, R-Z cards to divide them in 3 piles

 *Last person to talk on last day should leave laptop up for looking at Questions

=== Tear-down ===
 * There are boxes for the laptops, and the boxes should contain complete sets of four: four laptops, four power-supplies, and four mice (plus four USB disks if going by old setup).  nmrclass7-18 go back in their home cabinet in south central.  nmrclass19-27 go to the 2nd floor storage closet.


=== Old Setup Details ===
 * '''Wireless Network setup''' (More details on wireless setup can be found [[NmrClass|here]])
   * connect the white wireless router box WAN plug to the NMR orange network plug (note: one of these doesnt work, use the one that does!)
   * connect any outlet on the white router box to any outlet on the 8 port ethernet switch (switch! not hub)
   * put a 4 or 5 port ethernet hub at the end of each row of tables (at the wall end)
   * run ethernet cabling from the 8 port switch to each of these hubs
   * run ethernet cabling from the hubs to each laptop location 
   * some of the ports on the 8 port switch can be used to connect laptops at the front of the room
   * if the internet doesn't work, run:
     * su root
     * password: 
     * service network restart
   * ''note'': all the laptops get routed through the router box, because it serves as a dhcp server.  make sure that the 8 port switch is plugged into the router, not the wall ethernet plug (which should be connected to the router).

  * '''Laptop setup'''
   * each table gets one laptop, with a mouse (and USB disk if old setup).  
   * The external hard-disk must be connected to one of the two USB ports on the side of the laptop (right-side on the black Vostros, left-side on the white Inspirons).  These are the 400Mbs USB ports.  The USB ports on the back are only 12Mbs.  

 * Class set up for Environmental Services *
Room set up as follows: <<BR>>
4 rows of 3 tables and 1 row of 2 tables where the pole is located. (total of 28 seats at the tables) <<BR>>
1 row of 8 chairs along the right side of the room and 1 row of 8 chairs in the back of the room. <<BR>>
3 tables out the room with 2 chairs.<<BR>>
One easel at the front of the room. <<BR>>
2 chairs at the front of the room. <<BR>>


 *Set up tables and chairs (Call Environmental Services if need more) for participants, auditors, staff; tables for coffee and registration (see set up description at top of page)
 *bring down name tags, pens, shuttle schedules, installation sign-up sheet, and participant checklist for registration table
 *put up signs directing people to the course: at West entrance, East Entrance, along the path from East to West side of building, on 2nd floor parking garage entrance, at top of stairs on 2nd floor near parking bridge
 *put up foam course signs on easels (one at East entrance and one at West entrance)
 *Test projector, laser pointer 
 *Set up class easel and white board in back of room with login and password info 
 *Put reprints on table near windows
 *Put course books on desks
 *Put up clocks (check batteries) 
