#acl JenniPacheco:read,write,delete,revert DavidSalat:read,write,delete,revert VasanthPappu:read,write,delete,revert  LouisVinke:read,write,delete,revert
== Recon Checker ==

The recon checker will run for one subject, or a group of subjects, and performs a relatively thorough QA check on the outputs of a !FreeSurfer cortical reconstruction.  It will verify the !FreeSurfer version used on each subject and check for the existance and order of all the files that should have been created in the recon process.  It will identify any outliers from subcortical segmentation volumes.  It will then take snapshots of your recon and store them in a specified output file, allowing you to see an html report of all the subjects you have run.

==== Recon Checker Options ====
{{{
USAGE: recon_checker -s <subject1> [<subject2> ...] -o <output file>
Options:
    -sf <subject file>: specify a file with a list of subjects. May be used
                        instead of -s or -subjid to specify subjects.
    -outputfileorderfile <file order file>: specify a file which lists the
                        proper order of the output files.
    -ignore <process1 to ignore> <process2 to ignore> ...: specify processes
                        to ignore
    -detailed: take a more detailed set of snapshots

    -overwrite: take all snapshots, even if there are previously taken ones.

    -genoutputorderfile: generate the file order from the first subject.

    -checkasegoutliers
    -nocheckasegoutliers
    -asegMeansFile <file>
    -makeAsegLookUp <file>: will generate an Aseg LookUp table, called <file> from
                        your subjects that can be used to identify aseg outliers.
    -checkstatuslog
    -nocheckstatuslog
    -checkoutputfiles
    -nocheckoutputfiles
    -takesnapshots
    -notakesnapshots
    -snapshotsonly: control program execution
}}}


==== Check FreeSurfer Versions ====


==== Check Status Log ====

This will go through your subjects {{{scripts/recon-all-status.log}}} and verify that you've run the steps in the correct order.  If you have it will display a message like this:
{{{
In recon_all_status_log_checker
subject1 COMPLETE
}}}

If there is a problem with the order of steps in the {{{recon-all-status.log}}} it will display a message like this:
{{{
In recon_all_status_log_checker
subject2 STEPS_MISSING
}}}

It will also output where the mishap is and perhaps offer some further information about what was run:

{{{
Expected to see the following steps before
#@# Tessellate rh Wed Jun 7 14:43:02 EDT 2006
in the recon-all-status.log file (line # 98):
--> Tessellate lh
--> Smooth1 lh
--> Inflation1 lh
--> QSphere lh
--> Fix Topology lh
--> Make Final Surf lh
--> Smooth2 lh
--> Inflation2 lh
--> Cortical ribbon mask lh
--> Sphere lh
--> Surf Reg lh
--> Contra Surf Reg lh
--> AvgCurv lh
--> Cortical Parc lh
--> Parcellation Stats lh
--> Cortical Parc 2 lh
--> Parcellation Stats 2 lh
However, these LH processes were executed previously.
Perhaps the RH output was modified and re-run without re-running the LH processes.
}}}

This is a quick way to check whether everything was run in an appropriate order or not.

==== Check Output Files ====
fails because no aseg look up option

==== Identify Aseg Outliers ====
where is the aseg mean look up table.  can we add a flag for these options.

==== Take Snapshots ====


==== Output Files ====
