#acl LcnGroup:admin,read,write,delete,revert

= Command Line Tool (CLT) Common Workflow Language (CWL) Conformance Project =

''Author: Nick Schmansky''

The goal of this project is to modify all the freesurfer command-line tools (CLTs) that contain implicit, or hidden, or 'stealth', input and output file specifications, to conform with the I/O specs of the Common Workflow Language (CWL), allowing unrestricted usage of all CWL functionality, eg. fully-parallelized runtime, by eliminating ugly workarounds to forced usage of SUBJECTS_DIR, subject name, hemisphere, and hard-coded references to paths like /mri and /surf. 

== Background ==
FreeSurfer is primarily composed of 'Command Line Tools'.  From [[http://www.commonwl.org/v1.0/CommandLineTool.html|Common Workflow Language (CWL) Command Line Tool Description, v1.0]], a Command Line Tool (CLT) is a non-interactive executable program that reads some input, performs a computation, and terminates after producing some output. Command line programs are a flexible unit of code sharing and reuse.  However, POSIX does not dictate computer-readable grammar or semantics for program input and output, resulting in extremely heterogeneous command line grammar and input/output semantics among program. This is a particular problem in distributed computing (multi-node compute clusters) and virtualized environments (such as Docker containers) where it is often necessary to provision resources such as input files before executing the program.

Often this gap is filled by hard coding program invocation and implicitly assuming requirements will be met, or abstracting program invocation with wrapper scripts or descriptor documents. Unfortunately, where these approaches are application or platform specific it creates a significant barrier to reproducibility and portability, as methods developed for one platform must be manually ported to be used on new platforms. Similarly it creates redundant work, as wrappers for popular tools must be rewritten for each application or platform in use.

== Need / Problem Statement ==

The Common Workflow Language (CWL) allows for specifying a processing stream, composed of CLTs.  If the CLT's follow the CWL CLT I/O guidelines, then a stream like the default stream executed by 'recon-all -all' can be constructed in the CWL.  This allows the workflow to be executed in any number of conforming compute environments, such as one that auto-parallelizes. If the CLT does not follow the CWL CLT I/O guidelines, then certain CWL workflow definitions, such as the parallelized equivalent of recon-all -all, are unusable, effectively blocking usage of CWL.

The CWL CLT I/O rules of interest are simple: 
 * 1. the CLT should support the command-line specification of the directory where input files are read, and separately, where output files will be written, and these must be allowed to be different directories.
 * OR
 * 2. the CLT should support the command-line specification of the full file and pathname to input file(s) and output files(s).
 * OR
 * 3. in the absence of either input directory and output directory specifications, or full file/pathname specification, then the current working directory shall be the default location to read input files and write output files.

Some FreeSurfer CLT's break these rules in two ways:

 1. Subject name must be specified AND that name is used to hard-code a pathname (ie. $SUBJECTS_DIR/<subject_name>) to input and output files where directories of each cannot be independently specified.  Example: mri_cc requires a subject name, and the pathname SDIR/mri must be used to specify input and output.  mri_cc does not support simply reading a fully specified input file/pathname and writing to a fully specified output file/pathname.  Ideally, mri_cc should support this use case:
{{{
mri_cc -aseg /some/path/someasegfile.mgz -o /some/other/path/someotheraseg.mgz -lta /some/very/different/path/somelta.lta
}}}

The CLTs used in the default 'recon-all -all' stream that operate this way (and break CWL compatibility) are:

 * mri_aparc2aseg
 * mri_cc
 * pctsurfcon
 * mri_segstats
 * mri_relabel_hypointensities

 2. If a filename is specified as an arg, the directory location for that file is NOT assumed to be the current working directory, but rather to be relative to the subjects dir and hardcoded paths /surf or /mri.

 3. The hemisphere must be specified, which is used to form filename.

The following CLTs are guilty of breaking rules 2. and 3.:

 * mris_inflate
 * mris_anatomical_stats
 * mris_sphere
 * mris_jacobian
 * mris_register
 * mris_fix_topology
 * mris_smooth
 * mris_volmask
 * mrisp_paint
 * mris_remove_intersection
 * mris_make_surfaces
 * mris_curvature
 * mris_ca_label

These CLTs need to be modified to allow CWL usage.

== Requirements ==

 * input dir != output dir : the directory where the inputs to a tool are found should not be the same as the directory where the tool writes its outputs.  this is necessary for security reasons.
 * full path specification of inputs and outputs : the tool should provide arguments for specifying the full pathname and filename to each input and each output.
 * no usage of environment variables in directory or filename specification : the tool should not rely on the specification of an environment variable (ie. SUBJECTS_DIR) when reading or writing inputs and output.

== Test Plan Overview ==

A FreeSurfer CLT should execute under this general test case, which will expose 
{{{
# prevent usage of environment vars in constructing a pathname
unsetenv SUBJECTS_DIR
unsetenv FREESURFER_HOME

# setup independent and arbitrary input and output directories, and put input files in the input dir
mkdir -p /some/path/indir
cp <all input files> /some/path/indir
mkdir -p /other/path/outdir

# execute CLT using args specifying input files and output files matching prior directory specs, and where a subject name is not used anywhere in the args
mri_clt -i /some/path/indir/infile -o /other/path/outdir/outfile -flag1 -flag2  
}}}

Each CLT that needs modification should have a test script constructed that runs this basic test, followed by a comparison of the output against a run using the existing (non-conforming) call sequence.

== Design Overview ==

 * modify mris_write (and mris_read?)

== Tasks ==

Create github issues for the following:  TBD



 * mri_aparc2aseg
 * mri_cc
 * pctsurfcon
 * mri_segstats
 * mri_relabel_hypointensities



 * mris_inflate
 * mris_anatomical_stats
 * mris_sphere
 * mris_jacobian
 * mris_register
 * mris_fix_topology
 * mris_smooth
 * mris_volmask
 * mrisp_paint
 * mris_remove_intersection
 * mris_make_surfaces
 * mris_curvature
 * mris_ca_label


== Status Notes ==
 *

== Concluding Remarks ==
 *
