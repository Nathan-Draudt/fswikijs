#acl WikiUserGroup:read,write,delete,revert All:
----
= Notes on FreeSurfer CUDA port =
----
''Author: Richard Edgar''

'''Index''' <<TableOfContents>>

''See also:'' [[http://surfer.nmr.mgh.harvard.edu/pub/articles/Edgar_GPU_Freesurfer.pdf|GTC 2010]] and [[http://surfer.nmr.mgh.harvard.edu/pub/articles/Edgar_ICCS2011.pdf|ICCS 2011]] 

== Naming Conventions ==
In the CPU side code, I use 'd_' for pointers which are for device memory, and 'h_' for pointers which were allocated via cudaHostAlloc. In the kernel code, I don't add 'd_' since all pointers/variables must be resident on the device.

I have also put in place namespaces - everything I've done is under the 'GPU' namespace, with 'Classes' and 'Algorithms' beneath that. Well, the GCAmorphCPU hides out under the 'Freesurfer' namespace. I have thin wrapper routines outside these namespaces, to make them callable from plain C. The declarations of the GCAmorph routines are tucked into gcamorph.h. In general, my '.h' headers are safe to use in C code, whereas '.hpp' ones are only for C++.

== GPU Algorithms ==
There is little-to-no cleverness in the algorithms used by the GPU. I barely even use shared memory to get speed ups, on the grounds that transfer times far outweighed such optimisations. My general approach was to find a large loop over voxels, and change that into a grid of threads (one thread per voxel or column of voxels). Lots of the 'work' done in FreeSurfer matches this description, so once the data were on the GPU, porting the code was generally fairly straightforward. I did change a lot of accumulations into reductions (using thrust), but that was about it. The only point where the GPU algorithm is substantially different from that on the CPU is in MRImean, where I realised that the mean could be expressed as a convolution with three 'top hat' functions, thereby turning the code from O(n^3) to O(n). This change could be made to the CPU code as well.

Routines which have a GPU port have an #ifdef FS_CUDA inside them, which will dispatch the GPU version if linked against libutils_cuda.

== Source Files ==
||||<tablewidth="852px" tableheight="395px"style="text-align: center;">'''List of source files''' ||
||'''File''' ||'''Purpose''' ||
||affinegpu.hpp, affinegpu.cu ||Class to hold affine transformations on the GPU (and unpack from CPU MATRIX structs). Also has a simple 2x2 matrix class tucked away inside ||
||affine.h/affine.hpp ||SSE enabled Affine transformation types for C and C++. The C version has more routines in its API. ||
||chronometer.h/chronometer.hpp/chronometer.cpp ||Millisecond resolution timers for use from C and C++ ||
||ctfactory.hpp ||'Factory' class to take a VolumeGPU, copy it to a cudaArray, and bind it to a texture. Everything has to be done at construction (since textures are nasty beasties), and the factory takes ownership of the cudaArray (so it doesn't have to be freed manually). ||
||cudatypeutils.hpp/cudatypeutils.cu ||Lots of little utility routines, such as equality checks for dim3, arithmetic operations for float3, and conversions between dim3 and extent. ||
||devicemanagement.h/devicemanagement.cu ||Contains routines to get hold of a CUDA device (as specificed by environment variable), and also to print out all of the GPU timers maintained by my code. ||
||fixedmap.hpp ||Templated class to implement a map, inspired by std::map but of fixed maximum size. Should work on both the CPU and GPU. ||
||gcalinearnode.hpp/gcalinearnode.cpp ||Implementation of the 'GCA_NODE' side of a GCA, but using linear memory. Has lots of auxiliary arrays to enable this to be done without devouring gigabytes of RAM. ||
||gcalinearprior.hpp/gcalinearprior.cpp ||Implementation of the 'GCA_PRIOR' side of a GCA,using lineary memory (similar to gcalinearnode.hpp/gcalinearnode.cpp) ||
||gcamcomputegradient_cuda.hpp/gcamcomputegradient_cuda.cu ||Implementation of gcamComputeGradient using the GPU routines. Basically a wrapper around a lot of other GPU functionality. ||
||gcamfots_cuda.h/gcamfots_cuda.hpp/gcamfots_cuda.cu ||Implementation of gcamFindOptimalTimestep for the GPU. I believe that this is the main driver for the 'energy' routines in mri_ca_register ||
||gcamorphcpu.hpp/gcamorphcpu.cpp ||This is gcamorphgpu implemented on the CPU. It is used by part of gcamLabelTerm, since I couldn't figure out how to parallelise all of that routine. It maintains the same memory layout as the GPU, with the result that the routines in question end up being about 2x faster than the original CPU implementations. ||
||gcamorphenergy.hpp/gcamorphenergy.cu ||The 'energy' terms I've implemented for mri_ca_register ||
||gcamorphgpu.hpp/gcamorphgpu.cu ||Implementation of the GCA_MORPH on the GPU. Not all fields are copied, and it assumes that there's only one 'input' (so there's only a single mean and variance, not a set of means and a covariance matrix). Also downcasts everything to float, rather than use the mismash of the GCA_MORPH_NODE. Copies to and from this are very slow, since the CPU code runs z fastest, but I run everything x fastest on the GPU ||
||gcamorphtermgpu.hpp/gcamorphtermgpu.cu ||Implementations of the 'terms' for mri_ca_register on the GPU ||
||gcamorphtestutils.h/gcamorphtestutils.hpp/gcamorphtestutils.cpp ||Routines which read and write a GCA_MORPH in NetCDF format. This writes out all of the fields I use in the GPU port, so that I can be sure that things change appropriately. ||
||gcamregisterlevel_cuda.hpp/gcamregisterlevel_cuda.cu ||Implementation of gcamRegisterLevel on the GPU ||
||gcamregisterpipeline_cuda.cu ||Pipelines two stages of mri_ca_register (entry point is in the gcamorph.h header file) ||
||gcamRemoveLabelOutliers.hpp ||Dead file (I think) ||
||gcamremovenegativenodes.hpp ||GPU version of gcamRemoveNegativeNodes. Used by gcamRegisterLevel ||
||gcanodegpu.hpp/gcanodegpu.cu ||Implementation of the GCA_NODE in packed linear memory on the GPU. Has several auxiliary indexing arrays ||
||gcapriorgpu.hpp/gcapriorgpu.cu ||Implementation of GCA_PRIOR in packed linear memory on the GPU. Again, has auxiliary indexing arrays. ||
||gcasgpu.hpp/gcasgpu.cu ||Skeleton implementation of the GCAS, used by mri_em_register ||
||gcautils.hpp/gcautils.cpp ||Helper routines to find the maximum sizes of a GCA ||
||generators.hpp ||Classes to generate transforms for mri_em_register, given a 1D index. Essentually encapsulates multiple linear progressions, and turns the 1D index into indices for each in turn. ||
||minmax.hpp ||Simple class which keeps track of the largest and smallest numbers it has seen. ||
||mriconvolve_cuda.h/mriconvolve_cuda.hpp/mriconvolve_cuda.cu ||Convolutions on the GPU in 1D and 3D. Should really operate on the VolumeGPU type, but I never got around to fixing that. ||
||mriframegpu.hpp/mriframegpu.cu ||Implementation of a single MRI frame on the GPU. Only copies data it needs from the CPU structure. Based on the VolumeGPU. ||
||mrilabels_cuda.hpp/mrilabels_cuda.cu ||Routines used by mri_segstats on the GPU. Uses atomic floating point, so requires Fermi ||
||mrimean_cuda.h/mrimean_cuda.hpp/mrimean_cuda.cu ||Implements MRImean on the GPU, via three convolutions (hence ''much'' faster than the CPU) ||
||mrivol2vol_cuda.h/mrivol2vol_cuda.hpp/mrivol2vol_cuda.cu ||Implements the volume to volume MRI transforms on the GPU. Only offers nearest and trilinear interpolation, since they're based on textures. Also, the texture interpolation ensures that the match to the CPU will not be perfect. ||
||testgpu.h ||Apparently a dead file ||
||vecvolgpu.h/gecvolgpu.cu ||Encapsulates a vector volume, backed by three float arrays, rather than a float3 (for improved memory alignment). I'm not sure if anything really uses it, though (gcamorphgpu.cu has routines, but I don't think they're called) ||
||volumecpu.hpp ||Implementation of VolumeGPU for the CPU (used by gcamorphcpu) ||
||volumegpucompare.hpp ||Find maximum absolute differences and L2 norm errors for volumes on the GPU ||
||volumegpu.hpp/volumegpu_impl.hpp ||A basic 3D volume on the GPU, holding any datatype in pitched memory (for alignment). Has a 'manager' class on the CPU, and a 'mutator' class on the GPU, with a conversion operator so that kernels can be called directly with 'manager' arguments. Used throughout my code ||


== Programs ==
=== mri_ca_register ===
I was unable to get all of gcamLabelTerm onto the GPU, so for one of the stages of this routine, the data are brought back to the CPU, but retain the GPU data layout (gcamorpucpu.cpp). The corresponding routines wind up being about twice as fast on the CPU as their original counterparts -food for optimisation thought.

Energies and terms which aren't used with default arguments are not ported to the GPU, although I think that in all cases, the program will abort with an error message.

The main entry point for the GPU is now in gcamregisterpipeline_cuda.cu

=== mri_em_register ===
Only gives identical results to the CPU when the FAST_TRANSLATION and FAST_TRANSFORM #defines are turned off. In this case, the affine matrices are computed on the CPU and sent to the GPU for processing, rather than being constructed on the GPU. This cuts down the level of parallelism, with the result that the program runs much more slowly.

My efforts to characterise the differences in the transforms have not met with much success, since I can't get the CPU version to converge as I change the 'spacing' (i.e. number of sample points from the GCA) and the 'clamp' (where GCAcomputeLogSampleProbability constrains each individual log_p). I'd like to work on the search density in transform space, but I've not yet worked out which command line switches I need.

=== mri_segstats ===
I've ported the 'volume' side of this, but not the 'surface' - hence, the overall speed up isn't great. Also, it has to use an atomic floating point addition at one point, so the _cuda version only actually uses the GPU when compiled for Fermi.

=== mri_vol2vol ===
Implemented using textures, which affects interpolation slightly (GPUs only interpolate to 256 intermediate locations). I think I've got all the boundary conditions sorted, but they are not always clear in the CPU code.

== Datastructures ==
In general, the GPU versions of data structures don't copy all of the CPU data. Only data processed by the GPU will be copied.

Another thing: the algorithms tend to run on 16x16 blocks, sweeping through z. It's highly probable that switching to 32x<something> would be better on Fermi (and possibly ditching the z sweeping too, running one block per z coordinate). However, along with most other possible GPU-based optimisations, I've not looked into this, on the grounds that CPU-GPU transfer times dominate.

=== GCA ===
I have started putting together an implementation of the GCA on the GPU - see gcanodegpu.cu and gcapriorgpu.cu (and the corresponding gcalinearnode.cpp and gcalinearprior.cpp, which were experiments on the CPU). These wrap all of the variable length multi-dimensional accesses into packed 1D arrays. However, I've not actually implemented any 'real' FreeSurfer routines using these. I had been prepping it for mri_ca_label, but concerns over accuracy in the rest of the pipeline put this on the back burner.

=== GCA_MORPH ===
This structure is very slow to copy to the GPU, since not only do I have to unpack the array-of-structures, but I also transpose the data order, so that x runs fastest (which the GPU expects). For this reason, mri_ca_register only showed large speed ups once the entire pipeline was on the GPU - until then, the GPU actually made things slower. If other programs make use of some of the higher level routines (such as gcamFindOptimalTimestep - see also gcamfots_cuda.cu), then speed ups can be obtained.

I have added (in gcamorphutils.cpp) the ability to write out GCA_MORPHs in NetCDF format, so that I can run tests more easily, and without disrupting the 'normal' output of GCA_MORPH data to m3z format.

GCAMORPH_ON_GPU is a test for Fermi because of kernel argument passing on those cards. Every field of the GCA_MORPH_NODE becomes a volume in its own right on the GPU, with associated dimensions and memory pitch (there's a validate method in the class, to ensure that all the dimensions match at all times). I use an 'easy' way of passing in the fields required for a given kernel, and with the multiply-repeated dimensions, the size of the kernel argument list can easily exceed the 256-byte limit of pre-Fermi GPUs.

=== MRI ===
Since the datatype is simple and runs x fastest, MRI datastructures can be put on the GPU quite quickly. Any program which calls conv1d, convgaussian or mrimean will see small speed ups if compiled with FS_CUDA turned on.

=== Affine Matrices and SSE ===
Noting that a lot of time seems to be spent doing matrix multiplies of 4x4 matrices, I created my own 'AffineMatrix' type (in both C, C++), and use SSE instructions to speed things along a bit. It has modest performance benefits on some codes. However, getting it generally used means tampering with some of the most basic datatypes (e.g. MRI), and that tends to generate a lot of pain (it took a day just to change one of the matrices over).

== Testing ==
I have an extensive set of tests under 'test_tm/' built on the 'tm' framework (from Robert McLay at TACC). These run off CPU and GPU versions of most of the routines I've ported, and compare results. The test programs themselves are in 'cudatest'

Not all tests pass (1179/77/74 is the usual), largely due to floating point differences. The CPU code often goes into double precision, whereas the GPU sticks to single. When things are being done at the limit (and arguably beyond) of floating point arithmetic, differences crop up.

My workstation avebury checks out a copy of FreeSurfer each night, and builds it. The cluster then picks this build up, and runs all the tests on it. The scripts which are run are in the 'nightly/' directory in my home directory.

I have other sets of tests, notably to run aseg_tests on the 27 brains which have manual segmentations. These are not part of the main test tree, since they take much longer to run - all brains are run with all available GCAs on both the CPU and GPU. The checked out repository is in ~rge21/clusternfs/aseg_tm. The following attachments show Dice coefficients computed against manual segmentations for both the CPU and GPU streams, using the RB_2008-03-26 GCA file:
[[attachment:Dice-RB_all_2008-03-26-00.pdf]]
[[attachment:Dice-RB_all_2008-03-26-01.pdf]]
[[attachment:Dice-RB_all_2008-03-26-02.pdf]]
[[attachment:Dice-RB_all_2008-03-26-03.pdf]]
[[attachment:Dice-RB_all_2008-03-26-04.pdf]]

'tm' is installed in the "hermes" directories under ~rge21/avebury01nfs/opt/ and paths are set up in Configurations/Current/lua.bash

== Repository ==
I run a Redmine virtual machine on avebury http://avebury-vm.nmr.mgh.harvard.edu/redmine/ which contains my own mercurial repository for FreeSurfer. I maintain a bridge between CVS and mercurial in ~rge21/avebury01nfs/cvshgsrc/ My main 'work' repository is ~rge21/avebury01nfs/dev-hg/

''Note:'' there is a backup of everything on in /local_mount/space/avebury/1 (which is ~rge21/avebury01nfs) in the dir /local_mount/space/avebury/2/BACKUP

== Future Ramblings ==
Rather than have gcamorphenergy.cu and gcamorphterm.cu, each holding a GCAmorphEnergy and GCAmorphTerm object respectively, there should be one algorithm class for each energy/term pair. The current set up is a reflection of the fact that I did all of the energies first, and then the terms.

Since the energy computations all follow the same general pattern (evaluate some function over the volume, then do a reduction sum), it ought to be possible to write a template class to encapsulate the basic functionality, and have each particular instance supply a functor to compute the relevant values.

The CPU code darts between float and double with wild abandon, whereas I've kept to float on the GPU. This was originally because GPUs had a big 'double penalty' but I've kept it even with Fermi. The MRI data is 8 bit, and located on a 256^3 (i.e. 8 bit) lattice. Given that, single precision still has 16 mantissa bits left to work with - I feel that going to double precision for anything should require careful justification. Just saying the algorithm doesn't converge otherwise shouldn't suffice, since the input data have so little precision the convergence is probably on noise. Switching precisions can be troublesome. For example:

{{{
float f, f1, f2;
double d;
// ....
f1 = f + d;
f2 = f + static_cast<float>(d);
}}}
You can't assume that f1==f2 in this case, since the rounding gets done at different points.

'nint' in utils.c should be replaced by an IEEE compliant version. I hate to think of the havoc this could unleash on previously processed results, though.
