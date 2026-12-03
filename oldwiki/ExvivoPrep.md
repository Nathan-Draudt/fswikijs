#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Exvivo-Prep.aspx
----
<<BR>>
<<BR>>
<<BR>>



== Things to determine before a scan slot ==

 *Sample to scan: will depend on project priorities 
 *Coil to use: will depend on size of sample 
 *ROI (Region Of  Interest): depends on project
 *Resolution and Sequence: depends on ROI and coil, PI or Andre would decide
 *Protocol/Sequence: depends on coil and project; if you are trying something new you may need a new sequence or to adapt a protocol from another project
 *Number of runs needed (if applicable): depends on whether there is a minimum needed for project and how much scan time you have. 
 *Flip angle(s) (if applicable)
 *QA info to acquire: B0 +/or B1 fieldmaps? Positive + negative readout?

== Tuning the coil ==
*Instructions for the EC and MT coils, which we don't currently use but may want to for a specific reason in the future, are in italics. 

 1. Place the sample being used in the coil.
   *For a single channel coil (including the small and large solenoid coils), plug the coil cable into the network analyzer. You may need to connect a longer cable to it so it reaches the network analyzer. The cables hang on the wall behind the door of the RF lab. 

   *For EC coil, put enough padding to minimize the movement of the sample.
For the 7ch EC and the 8ch MT coil, connect all the cables except for one to a circuit board (in RF lab) and connect the remaining open cable to the network analyzer using a coaxial cable. Connect the current I/P to the circuit board and adjust the current to around 0.5 A (which is apprx. 0.1 A for each coil connected to the circuit board)

  *Make sure you connect to port 1 on the network analyzer. 

 1.  Turn the network analyzer on. (*If you are using the old analyzer – last one on the left- see different instructions below*)
	
Make sure the display is on S11, as you are connected to port 1 on the analyzer. If the display is on S21, then press 'measure' button on the right side of the analyzer (with all the buttons) and select S11 when the option comes on the screen.

 1.  Now press 'mkr' or 'marker' button (one of the buttons on the right side) and enter 297.18 and press M/µ. This puts the arrow at the frequency you choose.

4.  Press 'Center' and enter 297.18 and press M/µ. This puts the frequency you are interested in at the center of the screen. If it doesn't work, press enter again and it'll show you what it is set at.

5.  Press 'Span' and enter 100 and press M/µ. This zooms into the center so the dip takes up most of the screen.

6.  Press 'Scale' and the 'auto scale' button (the black button at the very top, to the right side of the screen). This zooms into the peak on the vertical axis so the amplitude fits the screen.

7.  Tune the array, whose cable is plugged into the network analyzer. For the solenoid, there are 2 sets of trimmer capacitors one for frequency adjustment  and the other is for the match. If the peak appears away from the desired freq (297.18MHz) then adjust the frequency trimmer caps, they are a pair- one on each side of the coil. Try to ge the dB value to about 20-25 dB. 

8.  For the multi channel coils, connect all the cables in turn to the network analyzer, repeating the same process (for 7ch EC and 8ch MT coils). Note down the value displayed at the top right side on the analyzer's screen (for all the arrays if applicable). 
It has units in dB.

9.  For 7Ch EC and MT coil (or other multiple channel coils), you also have to measure the decoupling between the arrays. You do this by connecting the another cable from the coil to Port 2 on the network analyzer. Now you are using both the ports on the analyzer. The remaining cables from the remaining arrays are connected to the circuit board like before. Now press 'Meas' and and press the black button at the very top next to S21 displayed on the screen.

NOTE: Do not tune any of the arrays.  
Just note down the dB values displayed on the screen.
For EC coil, do this by connecting channels 1&2, 2&3, 4&5, 6&7.

Tuning on the Old Network  Analyzer (last one on the left in the RF Lab)

1. Plug the coil into port 1 of the network analyzer
2. Turn network analyzer on and hit 'Preset'
3. Press 'Frequency' button, this will give you options on the screen, choose 'Center' and enter 297.2 MHz
4. Press 'Frequency' button,  then choose 'Span' and enter 100 M/
5. Press 'Marker' button and enter 297.2 MHz
6. Press 'Meas 1' and choose S11 on the screen 
7. Tune the frequency so that the arrow is at the peak of the dip and then adjust the match to make the dip as deep as it will go, do this until you are at the desired dB values.
8. When you are done unhook the wire from the coil and make sure the dB value is around -1 with no coil attached, just the wire hooked up to the network analyzer.  If it is -1 then plug the coil back in and record the dB value.  


TROUBLESHOOTING
a.  When you pull out the wire and the dB is not -1 but something else like -40
   - Press 'Cal' then choose 'default 2-port' on the screen, this should bring the dB value to around -1
         - Hook wire back into coil and check that coil is tuned correctly
b.  While tuning the frequency, while arrow is going towards peak the dB value is getting 
      larger (i.e. -6dB instead of -20dB), unplug wire from coil and repeat steps above
