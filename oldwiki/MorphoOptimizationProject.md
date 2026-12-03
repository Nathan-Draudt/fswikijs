#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Morpho-Optimization-Project.aspx

----
<<BR>>
<<BR>>

= Morpho SBIR - FS Optimization Project =
== Overview ==
CorticoMetrics, LLC was awarded NIH STTR Grant No. 4R44NA089090-02, titled “MRI brain morphometry for computer-aided detection of neurological disorders”.  Publicly available information on this grant is found at [[https://projectreporter.nih.gov/project_info_description.cfm?aid=9321735|the NIH Reporter website]].

The grant aims include efforts to decrease the overall runtime of the open-source software package for neuroimage analysis called ‘FreeSurfer’. This software, mostly written in C/C++, compiled for Linux (CentOS 7), is composed of a number of command-line tools (CTLs) implementing a processing stream of T1-weighted MRI scan data of the human brain resulting in quantitative measures.  CorticoMetrics' approach to accelerate this code included compiler updates and optimizations, including OpenMP directives of select routines.  Work to improve the maintainability of the code through elimination of unnecessary 3rd party package build dependencies was also performed.

Bevin Brett, of Emtpgeek Consulting, conducted work in this areas from August 2017 through September 2018.  In the [[MorphoOptimizationProject_Reports]] page, a raw summary of work is described, upon completion of various stages.  A comprehensive summary of the major areas of work is found below, mainly describing the work to reduce the runtime of several critical tools (mri_em/ca_register, mris_sphere/register/make_surfaces/fix_topology).  The work resulted in about a 41% reduction in runtime of recon-all (-all -parallel -openmp 8) over FS v6 (5.6 hours down to 3.3 on machine 'terrier').

The work was conducted in the public github repo, [[https://github.com/emtpgeek|documented in the emtpgeek contributor page]].

== Lab Talk ==

[[attachment:bbrett-optimize-14june2018.pdf|Here are the slides for Bevin's June 14, 2018 presentation: Making Freesurfer Faster.]]

== Reducing recon-all elapsed time ==
The approach I have been taking is described in articles such as https://software.intel.com/en-us/articles/de-mystifying-software-performance-optimization Simply put, repeatedly

 1. Create a repeatable test whose performance matches the production application
 1. Measure where this test is spending its time
 1. Study the places where 10% or more of the time is being spent.
 1. Prioritize them, considering possible benefits, time to implement an alternative, and impact on long-term maintenance of the code
 1. Try to improve each of them in turn

Improving one place involves several steps

 1. Create a smaller repeatable test that exercises the place the same way the main test does
 1. Consider whether to reduce the execution time by (a) slight changes to the serial code, (b) a different algorithm to achieve the same results, or (c) parallelizing the serial code
 1. Consider how to test that the new code gets the same results as the old code
 1. Write the new code, and time both it and the old code
 1. If there is no timing benefit, go back to step 2
 1. Write the comparison of the results
 1. Verify the new results are acceptable - preferably identical but this is not always possible
 1. Verify the new code makes a useful improvement in the original large repeatable test
 1. Request the change be pulled into the dev branch

While the best cases can see some places in the code have decreases of 10x or more in execution time, it is important to note:

 1. If the program consists of equally time-consuming sections  A B and C, reducing C from  1 minute to 1 second while only reduce the execution time from 3 mins to 2 mins.  All three must be done to get a true 10X speedup, and by the time the hottest loops are improved, it often turns out there is a huge amount of code causing the last 20% of execution time which will be almost impossible to speed up
 1. Programs use CPU's, memory, and I/O.   Introducing parallelism means more CPU's are available but they increase the burden on the memory subsystem.  Unless the code is very carefully tailored to use the memory caches efficiently, somewhere around 2-4 cores the memory subsystem becomes the bottleneck.

==== The repeatable test - recon-all ====
==== Measuring the repeatable test - ROMP, the log file, atop, and others ====
==== Creating the repeatable smaller test ====
==== Measuring the smaller test - ROMP, oprofile, mgh_malloc, VTune ====
Execution time can be measured using one of several tools, see [[MorphoOptimizationProject_profiling_execution]]

Malloc et. al. counts and sizes can be measured using mgh_malloc.h, see [[MorphoOptimizationProject_malloc]]

==== Changing source code ====
Changing source code has two competing challenges - not introducing more bugs, and not introducing complexity.  More bugs could be avoided by changing as little source code as possible, but this results in the bug fixes and new functionality looking like add-ons rather than part of the initial design.  In the long run this results in more bugs, and more maintenance problems, rather than fewer.  On the other hand changing code just to make it meet a different person's opinion of style causes unnecessary disruption.  I have tried to walk between these limiting factors, trying to leave the areas that were changed easy for future maintenance, with the additions looking properly integrated, without introducing gratuitous changes.

==== Getting same results across compilers, systems, and algorithms ====
Unfortunately floating point operations, random number generators, and sorting algorithms are not defined precisely enough to get identical results when rebuilt - whether the rebuild is for changed optimization options, a new release of a compiler, a new operating system, or a new set of libraries.  See MorphoOptimizationProjectConsistentSerialAlgorithms for some examples of problems, and how to avoid them.

==== Introducing parallelism ====
The [[MorphoOptimizationProject_addingParallelism]] page describes the approach used

==== Improving parallelism ====
There are four main causes for parallelism not resulting in speedup
 1. Insufficient work per thread
 1. Excessive locking
 1. Excessive memory traffic
 1. Work not spread equally between the threads
These are all discussed in [[MorphoOptimizationProject_improvingParallelism]].

==== Debugging serial code ====
The code should, in general, be as simple as possible, but sometimes optimized code is significantly more complicated than the simplest version of an algorithm.  Coding style should allow both simple easily understood code, and debuggable complicated algorithms.  Some general suggestions are here - [[MorphoOptimizationProject_codingStyle]]

Usually debugging consists of (a) identifying something is wrong, (b) identifying some earlier point where we believe the situation was correct, and (c) determining where the bad behavior crept in.  [[MorphoOptimizationProject_debuggingSupport|There are coding practises that many projects adopt to assist in this]]  See here also for debugging memory leaks.

==== Debugging parallel code, especially memory corruptions ====
When parallel code produces surprising answers, it may just be poorly interacting shared variables.  When the executable gets crashes - especially SEGV's - in code which has usually worked in the past, there may be corruptions in the malloc heap data structures or in the program's data structures.  Debugging both of these is described in the  [[MorphoOptimizationProject_DebuggingSegvs]] page.

==== Introducing better serial algorithms ====
The [[MorphoOptimizationProject_BetterSerialCode]] page describes the approaches used

==== Comparing old and new results ====
The [[MorphoOptimizationProject_ComparingOldAndNew]] page describes the approaches used

==== Debugging Results Changing When Thread Count Changes, or Across Runs ====
The [[MorphoOptimizationProject_DebuggingNondeterminism]] page addresses this problem

== Compiler update support ==
Supporting multiple compilers has several challenges

 1. They don't support quite the same dialect of the C or C++ languages - they have differing command line switches, different pragmas, and sometimes do or do not support some more recent language changes
 1. Especially in floating point and parallelism operations, they may get slightly different results than other compilers - or even than themselves when given different optimization options.
 1. Testing now requires compiling and executing several different ways
 1. The benefits vary wildly - one compiler may produce code for a tight loop that is 10x faster than another, while producing code that is only a few percent different for the rest of the application
 1. Conversely compilation speed may also differ by 10x, impacting the development effort

The only way to determine what needs to be fixed and what the execution time improvements are is to do the work - install the new compiler, try to build, fix the errors, verify the code is still acceptable with the existing compilers, and measure and compare the execution times.

Separately, Christian Larsen, of 2D Consulting LLC, conducted a test of building the GEMS2 C++ code with 'newer' compilers, and running [[Samseg]].  His notes:
 * I just did a (very) simple test, running samseg on a single volume with a gcc 5.4 and 7.3 ITK and GEMS2 compiled lib samseg base, respectively. It appears that we shave off 1 minute (37 mins gcc 5.4, 36 mins gcc 7.3), so that's a ~3% performance increase by upgrading the compiler (without any kind of statistical certainty). I've been able to output the same subject at @ 36 minutes on gcc 7.3 robustly, +/- 10 seconds during all tests I've been running for the past two weeks - so i think the measure is "relatively" safe.

== MINC replacement ==
As of [[https://github.com/freesurfer/freesurfer/pull/273git |commit #273]], the ‘MNI’ package (consisting of minc, netcdf and volume_io libs) is no longer necessary to include as an external package to build the freesurfer source.  The minimal essential source files from that package where incorporated into the freesurfer codebase (under minc_1_5_1 and netcdf_3_6_0_p1). No special build action is needed to facilitate this, except removal of usage of --with-mni-dir=”some path to mni package”.  --with-pkgs-dir can continue to be used, but it will ignore any MNI package installed there.  To use an external MNI package, the --with-mni-dir string must be used to override default usage of the internal minc and netcdf code.

== Cleanup and improvement of mrisurf.c ==
See [[Freesurfer_design]]

== Future work and notes ==
