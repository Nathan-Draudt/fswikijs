#acl ExvivoGroup:admin,read,write,delete,revert
<<BR>>
<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Histology.aspx
----
<<BR>>
<<BR>>



== Running the histology photo rig ==
 1. Turn on the power strip. Turn on the camera. Turn on the motor controllers.
 1. Verify that the camera is set to manual mode, shutter 1/10, apeture 16, and ISO 100.  Verify that the camera is focused and zoomed to a 0.940 inch wide field-of-view.
 1. Run '''_GO_HOME_.bat'''.  Verify that the camera is in the home (zero) position.  The home marker should be just barely visible in the lower left corner of the image.  (You will need to turn off the light to see the marker.)  
 1. If the home position is incorrect, run '''_MANUAL_MODE_.bat''', drive the motors using the white buttons, and run '''_SET_NEW_HOME_.bat'''.   Live``View mode may be useful for this (press the OK button on the camera; see manual for how to enable).  Turn off Live``View before running the batch.
 1. Edit '''_SCAN_BATCH_.bat''' to specify the number of slides.  The first argument is the number of slides in the ''x'' direction (columns).  The second argument is the number of slides in the ''y'' direction (rows).
 1. Run the '''_SCAN_BATCH_.bat''' script.  (Make sure Live``View is off.)
 1. After the batch is complete, copy the images off the memory card.

== Histology rig image processing ==
 1. See HistoRegister for information on running the '''histo_register''' program.
 1. Create a directory containing all of the photos for a batch of slides (and the batch's '''scan.conf''').
 1. In that directory, create '''slides.txt''' containing the slide IDs (in a comma-separated grid, with the same rows and columns as the scan).
 1. Use '''histo_register''' to run '''hstitch [''inputPath''] [''bgFileName''] [''outputPath''] [''outputPrefix'']''' where '''''inputPath''''' contains the input images, '''''outputPath''''' is the destination directory for the stitched images, and '''''bgFileName''''' is the name of a background image generated using '''hstitchbg'''.  All of the paths are relative to the '''dataPath''' (see HistoRegister).

== Histology rig image example ==
 1. Place the background image at '''[''dataPath'']/bg/bg.png'''.
 1. Place the input images at '''[''dataPath'']/histo/photoBatch1/*.png'''.
 1. Run '''histo_register [''dataPath''] histo/photoBatch1 ../bg/bg.png histo/photo I29''' (you can leave out the '''''dataPath''''' argument if it is already specified in the '''path.conf'''.

== Changing the zoom level ==
 1. Adjust the macro lens zoom.  Switch the motors to manual mode and adjust the ''z'' axis (blue buttons) until the image is in focus (use the viewfinder, not Live``View).
 1. Change the parameters in '''scan.conf'''.
 1. Take some photos of empty glass (no black borders) to use for a new background image.
 1. Generate a new background image by running '''hstitchbg [''inputPath''] [''outputFile'']'''.  The '''''inputPath''''' should contain one or more images of empty glass.  This command will blur and average the background images, to create a clean background for subsequent processing.

== Running the blockface camera system ==
 * Make sure the camera is set to manual mode, 5600K white balance, ISO 100, and aperture 10.
 * For polarization imaging, make sure all the optical elements are aligned so that the green light is centered on the camera's field-of-view.
 * For polarization imaging, set the exposure time to 0.3 seconds (0"3).
 * To calibrate the polarization imaging, run through a sequence of angles from 0 through 170, stepping by 10 degrees.  The initial zero position should be to the right.  The glass surface of the calibration device should be at the blade height.  After calibration, make sure the camera is focused to the tissue.

== Polarization image processing ==
 1. See HistoRegister for information on running the '''histo_register''' program.
 1. Copy the calibration images to '''[''dataPath'']/blockface/polarization/calib'''.  
 1. Copy the blockface polarization images to '''[''dataPath'']/blockface/polarization/input'''.
 1. Run '''pprep''' to pre-process the calibration images.
 1. Run '''pfull''' to generate polarization orientation images.
 1. Run '''pkey''' to generate an orientation diagram.

== Photo rig maintenance notes ==
 * The Arduino is running the '''cameraRelease''' sketch.
 * The Arduino should be associated with COM4 (this can be changed in the system settings).
 * The motor controllers are connected via COM1.
 * The motor limits are set with mechanical stops; these are very important to keep the machine from destroying itself.

== Blockface/polarization maintenance notes ==
 * The Arduino is running the '''blockface''' sketch.
 * The yellow button is connected to pin 8; it triggers the standard sequence.
 * The green button is connected to pin 9; it triggers the polarization sequence.
 * The LCD controller is connected via Serial1.  The yellow wire is connected to RX1 and the white wire is connected to TX1.
 * The input rotator is connected to channel 1.
 * The output rotator is connected to channel 4.
 * The rotator voltages are from the datasheet provided by Meadowlark.
