Describe Bay6Protocol here.

'''Scanning instructions / BAY6'''

'''A. General prep:'''

-remember to wash hands before and after all sample handling.

- Take brain out of fridge on morning of scan date so it can equilibrate to room temperature.<<BR>>- Remember to wrap bag closely around actual brain. Tape it down so it is flat as possible and not puckering the bag which can cause artifacts.<<BR>>-Label brain anterior vs. posterior and lateral vs. medial on wrapping (underpad).<<BR>>-Place brain inside appropriate 32 channel head coil with<<BR>>anterior side facing in towards the scanner bore and lateral side facing down to the floor. Check screen to make sure plugs are in completely.<<BR>>-Secure the brain in place with cushions so that it is difficult to move the brain with your hand yet the brain is not squished.<<BR>>- Secure brain from sliding out of coil using a knee pillow secured to the scanner bed with restraints.<<BR>>- Landmark the brain at ridges on right side of coil.<<BR>>

B. In control room: 1. Register the brain (putting bay6 in the name and whether it is a hemi or whole brain). 2.  Enter the Exam tab - the protocol to be run is exvivo_32ch_hemi (located under investigator Fischl) 3.  Drag and drop first localizer to scan queue. Open it and run adjustments (Options > adjustments).

 . ADJUSTMENTS:
  1. Frequency tab: Hit 'Go' until a Y (for Yes) shows up in running window on top of screen. The graph should show a single sharp, smooth peak. (peak may not look perfect until you go through all adjustments)
  1. Go to Transmitter Tab: Hit 'Go'. Wait for a combination of 180deg / Y(for Yes) in running window. Note the voltage generated when the 180/Y combination was reached and use this for the all further adjustments.
  1. Go to the 3D-Shim Tab:
   a. Hit 'Load Tune-up' button to change all values to default. Hit 'Apply'. b. Enter the voltage acquired in the Transmitter Tab measurements

discussed above.

 . c. Hit 'Measure' button. d. When image appears, hit 'Calculate' and the 2nd 'Apply' button

Observe the image - we are aiming for a series of brain images that are more uniformly bright as opposed to having regions of dark through them.

 . e. Run 3d-shim a few times (by repeating steps c and d) to see if

the image improves. At the best results you can get, return to the Frequency tab and enter the voltage value gotten at the end of Step 2 and hit Go until a 'Yes' shows up in the running window. Again, you want a sharp smooth peak in the graphical representation.

 4. Close the adjustments window and apply the localizer (hit apply)
 4. Examine the output of running the first localizer. Make sure brain is in desired position (brain is relatively straight).
  * If the brain is not straight, go into the scanner room, take out the bed and adjust the brain accordingly. Use the landmark button (||) to send the brain back to the same position it was in before.
 4. If the brain is straight but is off from isocenter making it not appear in the center of the screen, append this initial localizer that was just run (right click >> append) and adjust FOV as needed around the images, and run the localizer again.

4. Once satisfied with results of localizer, drag and drop the AFI-B1 scan, click ‘open’, and center the FOV mark center on the images and hit ‘apply’. Check that the voltage we are using is getting the desired flip angle (60) in the brain regions we are interested in.  5.Move over the SNR map, open it, adjust the FOV, and hit ‘apply’. Record the SNR values in the binder.

6.Move over the first main scan:  MEF_6e_TRMS_1mm_05deg This is a structural scan of resolution 1mm, with flip angle 5 deg.

 . Open it, adjust the FOV around the images (don’t change box size). Make sure    all brain is included in the FOV and that there is no bag or things outside     the Phase Encoding direction or the slice direction otherwise they will wrap.

Check the “system” tab on the lower menu bar to make sure the two ‘head’ coils (HEP, HEA) are checked rather than the ‘body’ coils. Then, apply the scan.

Check the FFT scale factor and record it in the binder. This can be found in the Sequence Tab under the Special Tab where it says Add. Scale Factor. Make sure this value is in the normal range compared to other similar scans. Record the value in the binder.

Once the AFI-B1 and SNR scans are finished running and you are happy with the position of the FOV box, you can run adjustments on the first main scan by going to  “Options > Adjustments”. To run the adjustments, follow the section on running adjustments on the first localizer described above (step 3). *Use the voltage value achieved in the first round of adjustments. *Take a snapshot of the shims once you are satisfied with them and save them in the Fischl folder. *Record values for T2* of best shim and FWHM. (describe this in greater detail)

 7. Next, pull over the T2_Space_1mm scan. Open it. Right click on the MEF_6e_TRMS_1mm_05deg that was run previously and choose 'Copy Parameters'. Choose 'Center of slices' and hit okay. Make sure all of the brain is included in the FOV box.

At some point from now until end of scan setup, you will see a pop up window warning you about nerve stimulation effects and asking you to confirm the continuation of the scan. Click OK when this pup-up message shows up.

 8. Next, right click on the 1mm/5deg first main scan you set up in step 6, and go to append. You will see this scan appended after the T2 space scan in your queue.

1.Double click on the newly appended scan to open it, go to the ‘contrast’ tab and change flip angle to 10, hit enter. 2.Right click on scan, go to ‘Properties’, and here, change the flip angle in the name to read 10 deg instead of 5. 3.Check the system tab for head coils checked rather than body. 4.Apply the scan Next, you will repeat step 8 to append scans of 15, 20, 25, 30 deg flip angles for the 1mm resolution.

9. Next, depending on which resolution the diffusion scan is going to be, you will drag over the structural scans that match that resolution (750um or 500um), and set them up for the same flip angles used for the 1mm scans for all 6 flip angles. Important:  when bringing over the first 750um or 500um scan of the respective series, copy the parameters (center of slices) from one of the 1mm structural scans onto the new resolution scan. Make sure all of the brain is covered by the FOV and nothing will wrap around. Check the system tab for coil selection (head should be checked, body unchecked). Thereafter, append the subsequent scans of this resolution from the first one of the series.

 1. Bring over the first diffusion scan for the 750um resolution and open it. Copy the parameters (center of slices) from the 750um structural scan in your queue onto the diffusion scan. Make sure all of the brain is covered by the FOV and nothing will wrap around. Check the system tab for coil selection (head should be checked, body unchecked). Apply the scan.

 1. Append at least two more (or as many can fit given the scan time) 750um diffusion scans from the first one set up in step 11, and hit apply for each scan.
 1. Add any other desired scans to queue.

Record necessary information into scan log binder: 1.Look at results of AFI_B1 scan:  Go to Viewing window, should already have the AFI_B1 scan map loaded, but if not, drag and drop it into the viewing window after localizing. Highlight all views by holding down Ctrl and clicking on them. Go through slice by slice w/ multiple slice scroll button on keyboard.  2.Still w/in the AFI_B1 map results, go to a set of slices with a lot of brain showing, and using the pixel tool, check if the flip angle is around 60 throughout the entire image. It is common for variation towards the outer edges. Also check that the voltage is near your target voltage acquired through running adjustments  3.Next, look at results of the SNR map to note values in the scan log. For the ‘rss’ and ‘optSNR’ values requested, you should note the maximum of the average values seen (avg), along with the accompanying max. value shown next to that avg value.  4.Look through the results of the first main scan (1mm/5deg) once it has finished running to make sure your data looks okay, especially around region of interest.

Put up do not disturb signs on scanner computer and imager door

Troubleshooting: What if FOV doesn't cover brain?  What if Freq peak is not smooth? What if AFI flip angles are way off?
