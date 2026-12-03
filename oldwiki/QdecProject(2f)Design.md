#acl LcnGroup:read,write,delete,revert

[[QdecProject|top]]

== Design ==

The KDE UML modeller tool 'Umbrello' was used to document class diagrams, and a simple use-case.

To open the qdec UML model, goto to the freesurfer source tree, and type:
{{{
cd qdecproject
umbrello umbrello.xmi
}}}

Or, [[attachment:QdecDataClasses.jpg|here is a snapshot of the class diagrams]].

Basically, the '''!QdecProject''' object is the main interface.  It is instantiated once by a qdec app.  The '''!QdecDataTable''' handles loading/saving the subject data from the qdec.table.dat file, into '''!QdecFactor''' and '''!QdecSubject''' objects.  When a user begins a 'design' session (selecting factors and subjects), this is stored in the '''!QdecDesign''', making use of a '''!QdecContrast''' object.  The '''!QdecFit''' object wraps the call to '''mri_glmfit''' (the 'stats' engine), taking the '''!QdecDesign''' object as its input, and results are stored in '''!QdecFitResults''' objects.

The '''qdecproject''' source directory is non-gui specific.  In fact, it builds a library which is used by the gui app, '''qdec''', found in the '''qdec''' source directory, and also by the command-line '''qdec_glmfit''' binary, which is used by the XNAT app.
