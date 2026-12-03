 '''= Explanation ='''
FSFAST makes extensive use of the FreeSurfer anatomical analysis. To link a subject's functional and structural data, create a "subjectname" file in the session directory. This file is literally called "subjectname" and its contents have the FreeSurfer subject name assigned during reconstruction and found in $SUBJECTS_DIR. You can create this file with any text editor (emacs, vi, pico).

FS-FAST will then get the name of the subject from "subjectname" file and automatically know where to find the anatomicals.

 '''== Example 1 =='''
Here is an example of how you can quickly make the correct subjectname file (after properly setting the $SUBJECTS_DIR and $SUBJECT environment variables. In this example, we assume that the anatomy and BOLD data live in the same place.

cd $SUBJECTS_DIR/$SUBJECT 

echo "$SUBJECT" >> subjectname 

 '''== Example 2 ==''' 
Suppose on the other hand, the anatomy and the BOLD data live in two different places. In that case, your session directory can be anywhere that the BOLD data lives, and the file subjectname lives there to so that Freesurfer can find the anatomicals.

cd random_place_where_bold_data_is
echo "$SUBJECT" >> subjectname
