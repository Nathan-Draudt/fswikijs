[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/groupAnalysis previous]

== Freesurfer group descriptor file (FSGDF) ==

This page describes the FreeSurfer Group Descriptor File (FSGDF)
Format (Version 1) as of 11/12/02. FSGDF is a way to describe a group
of subjects and their accompanying data. This can include class
membership and other continuous varibles (eg, age). [[BR]]
mris_glm command-line argument: [[BR]]
--fsgd fname <gd2mtx>
[[BR]]
The gd2mtx is the method by which the group description is converted into a 
design matrix. 

Legal values are:

   * 'doss' (different offset, same slope): this will create a design matrix
in which each class has its own offset but forces all classes to have
the same slope.
   * 'dods' (different offset, different slope): this value models each class with
its own offset and slope.
   * 'none': this value is used if neighter of the previous models work for your
particular analysis. Using this value requires that you specify the design
matrix manually.


The FSGDF is used
by mris_glm and tksurfer (and will be used by mri_glm, when it exists,
and tkmedit).  Group desgin matrices can be computed directly from
the FSDGDF. The FSGDF format uses tags to identify information.
{{{
  Example of a legal file:
 
  GroupDescriptorFile 1
  Title MyTitle
  Class Class1 plus blue 
  CLASS Class2 circle green
  SomeTag
  Variables             Age  Weight   IQ
  Input subjid1 Class1   10    100   1000		
  Input subjid2 Class2   20    200   2000
  #Input subjid3 Class2   20    200   2000
  DefaultVariable Age

}}}
[[BR]]
  Notes: 

   * The first line must be "GroupDescriptorFile 1".
   * Title is not necessary. This will be used for display.
   * Class only needs the class name, the next two items
      will be used in the display.
   * The third input is ignored.
   * DefaultVariable is the default variable for display.
   * SomeTag is not a valid tag, so it will be ignored.
[[BR]]
  General Rules:

  * Tags are NOT case sensitive.
  * Labels are case sensitive.
  * When multiple items appear on a line, they can be 
     separated by any white space (ie, blank or tab).
  * Any line where # appears as the first non-white space 
     character is ignored (ie, a comment).
  * The Variables line should appear before the first Input line.
  * All Class lines should appear before the first Input line.
  * Variable label replications are not allowed.
  * Class label replications are not allowed.
  * Subject Id replications are not allowed.
  * If a class label is not used, a warning is printed out.
  * The DefaultVariable must be a member of the Variable list.
  * No error is generated if a tag does not match.
  * Empty lines are OK.
  * A class label can optionally be followed by a class marker.
  * A class marker can optionally be followed by a class color.
