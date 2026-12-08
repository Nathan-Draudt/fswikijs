This page describes the !FreeSurfer Group Descriptor (FSGD) File Format
(Version 1) as of 11/12/02. FSGD is a way to describe a group of
subjects and their accompanying data (like a spreadsheet). This can include class
membership and other continuous varibles (eg, age). The nice thing
about the FSGD is that various !FreeSurfer programs can automatically
compute the design matrix from an FSGD file. The FSGDF is used by
mri_glmfit, mris_preproc, tksurfer, tkmedit. FSGD files are created automatically by qdec,
but qdec is currently (12/9/08) limited to two continuous variables
and two discrete variables with two levles. The FSGD format uses tags to identify
information.

In an FSGD, a '''Class''' is generally synonymous with a Group. A Class/Group is a specific level of a specific discrete Factor. Eg, if you have Gender as a Factor, then the Factor will have two levels (Male and Female). If the only Discrete Factor in your design is Gender, then there will only be two groups (Males and Females). If you have two Discrete Factors (eg, Gender and Handedness), then you will have four classes/groups (!MaleRight, !MaleLeft, !FemaleRight, and !FemaleLeft). 

Continuous Factors are referred to as '''Variables''' in the FSGD. These include things like Age, IQ, Weight, etc. 

There are numerous FSGD examples worked out [[FsgdExamples|here]].<<BR>>

Example of a legal file:
{{{
  GroupDescriptorFile 1
  Title MyTitle
  Class Class1 plus blue 
  CLASS Class2 circle green
  SomeTag
  Contrast groupdiff 1 -1 0 0 0 0 0 0 0 0 
  Contrast age 0 0 0.5 0.5 0 0 0 0 0 0 0 0 
  Contrast age-x-group 0 0  1 -1 0 0 0 0 0 0
  Variables             Age  Weight   IQ
  Input subjid1 Class1   10    100   1000		
  Input subjid2 Class2   20    200   2000
  #Input subjid3 Class2   20    200   2000
  DefaultVariable Age
}}}

Notes: <<BR>>
* The first line must be "!GroupDescriptorFile 1".<<BR>>
* Title is not necessary. This will be used for display. <<BR>>
* CLASS only needs the class name, the next two items (eg, "plus blue)"
will be used in the display.<<BR>>  
* The third input is ignored because of the hash (#).<<BR>>
* !DefaultVariable is the default variable for display.<<BR>>
* !SomeTag is not a valid tag, so it will be ignored.<<BR>>
* The Contrast tags can be used to create contrasts instead of creating text files and passing with --C to mri_glmfit


General Rules: <<BR>>

* Each subject is represented by an Input tag. <<BR>>
* The order of the subjects is not important but you must make sure it is consistent with the input to mri_glmfit (--y). <<BR>>
* Each subject must have values for all variables (no empty cells) <<BR>>
* Tags are NOT case sensitive. <<BR>>
* Labels are case sensitive. <<BR>>
* When multiple items appear on a line, they can be  
separated by any white space (ie, blank or tab). <<BR>>
* Any line where # appears as the first non-white space
character is ignored (ie, it is treated as a comment). <<BR>>
* The Variables line should appear before the first Input line. <<BR>>
* All Class lines should appear before the first Input line. <<BR>>
* Variable label replications are not allowed. <<BR>>
* Class label replications are not allowed. <<BR>>
* If a class label is not used, a warning is printed out. <<BR>>
* The !DefaultVariable must be a member of the Variable list. <<BR>>
* No error is generated if a tag does not match an expected keyword. <<BR>>
* Empty lines are OK. <<BR>>
* A class label can optionally be followed by a class marker. <<BR>>
* A class marker can optionally be followed by a class color. <<BR>>
