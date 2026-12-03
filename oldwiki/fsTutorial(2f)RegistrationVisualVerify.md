[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/funcRegistration previous]

== Verifying subject and orientation with tkregister2 ==


=== 1.0 Verifying subject and orientation ===
After registering two volumes, an important step is to verify that these datasets do in fact belong to the same subject (such mistakes are common enough to warrant mention!). Second, it is also important to verify that the functional volume is not Right/Left flipped relative to the structural scan. 

To confirm that all data belongs to the same subject, first check that the functional volume to be registered (specified in the command below in the {{{--mov}}} option), the subject id and the directory specified in your $SUBJECTS_DIR environment variable all correspond. A visual check should also be performed once data is loaded as well. Load the subject's data using tkregister2 as follows, using the first volume in the sequence of functional datasets as the volume to register:
{{{
tkregister2 --s bert-brf --mov f001.img --surf orig --reg junk.dat --regheader 
}}}

In this command line, the {{{--s}}} option represents the subject id, the {{{--move}}} option represents the functional volume that will be eventually be transformed during registration, the {{{--surf}}} option specifies that the white matter surface be used as an overlay, and the {{{--reg}}} option indicates the name of an ascii file into which the registration information is read or recorded. More detailed information about tkregister2 can be found [here]. This command should be either run from the directory containing the functional volume, or with its pathname specified. (is the functional data usually stored in the bert-brf dir, and automatically detected, or is it usually stored in a different place as it is in our tutorial data??)

'''1.1 Viewing different datasets using tkregister2''' [[BR]]

Tkregister2 will pop up the image window and GUI as shown below; using this tool, the visual check may be performed to ensure that all data belongs to the same subject, that the functional volume is not Right/Left reversed. The different datasets can be visually compared using the {{{compare}}} button in the bottom center of the GUI; this button toggles between a view of the surface overlayed onto the structural volume, and a view of the surface overlayed onto the functional volume. In either view, the surface overlay may be toggled on and off by selecting the image window to render it active and then using the {{{s key}}}.

Coronal, saggital and horizontal views can be displayed in the image window by clicking the labeled buttons on the GUI, and different slices in the volume are selected using the accompanying slider for each button. Zooming in on the image window is accomplished with the {{{+ key}}} or the {{{= key}}}, and zooming out with the {{{- key}}} or the {{{_ key}}}, when the image window is active.

attachment:misregisteredVolumes.jpg

'''1.2 Checking for errors in orientation''' [[BR]]]
A good way to determine whether the functional brain image is correctly oriented is to use the assymmetry of a subject's data; step through the volumes' slices in the view (coronal, axial, or sagittal) that corresponds to the data's capture plane to find cortical folds that can be used as visually distinct features. Check that these features appear to correspond on both the structural and functional scans as in the example below. 

attachment:placeholderImage-NotYetCreated


