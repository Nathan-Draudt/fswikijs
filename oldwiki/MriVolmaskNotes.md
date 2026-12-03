#acl LcnGroup:read,write,delete,revert

== Notes on mris_volmask ==
''Author: Krish Subramaniam''

mris_volmask is the ribbon generating binary. it takes the rh/lh pial and white surfaces, and the aseg.mgz volume, as input, finds the voxels within the surfaces (the ribbon) and outputs ribbon.mgz, lh.ribbon.mgz and rh.ribbon.mgz

==== VTK version: ====
3 years ago, Gheorghe wrote the C++ version mris_volmask.cpp which uses VTK datastructure. Specifically he uses vtkOBBTree() http://www.vtk.org/doc/release/4.0/html/classvtkOBBTree.html which is a datastructure to generate oriented bounding boxes. The idea is to make the surface as a boundingbox and use the vtkOBBTree::InsideOrOutside(point) method to figure out whether the point in the volume is inside the surface or outside the surface and use it to get a signed distance map. It is to be noted that both the mris_volmask methods ( vtk or non-vtk ) generate a distance map as outputs. The setting up of the OBBTree structure and the distance calculation is performed in the ComputeSurfaceDistanceFunction().

As far as the ribbons go, visually this seems to be the gold standard we are aiming for and trying to replicate it in non-vtk methods because the VTK lib is problematic building on strange platforms (clusters) and it'll be nice to simply eliminate it. ( it's a huge library )

==== non-VTK version: ====
This was added last year May. It essentially does 2 things:
fills interior of the volume using MRISfillInterior()
finds the distance transform using MRISdistanceTransform()

MRISfillInterior() generates a surface shell in the volume using MRISshell() which fills each face in the surface with lines and does a RAStoVoxel transform of the lines. The interior volume is got by negating the floodoutside volume (using MRISfloodoutside() ). Note that the distance transform needs an interior filled volume.

MRISdistanceTransform() calculates the signed distance map using the MRIextractDistanceMap() of the mri_fastmarching.cpp ( it makes use of the Fast Marching toolbox ).. I am yet to go into the algorithm and assuming it works.

Once the distance maps are generated, they are fed into mris_volmask:CreateHemiMasks() which generates the ribbons based on the distance maps.

Problems:
This code was the original culprit code which Nick found. The first problem with this is it doesn't make use of the partial voxel method which Andre wrote. Andre divides a voxel into 8 voxels ( 2 in each
direction ) and finds out how many voxels intersect with the surface and thresholds based on that. This seems to be a better method because if only a small amount of surface intersects with the voxel, the voxel
is excluded. So Andre replaces MRISshell() with MRISpartialshell() and MRISfloodoutside() with MRISpartialfloodoutside()

Another big problem is the apparent *shift*. The ribbon seems to be shifted or biased in one direction. It seems as if, if you shift the resultant ribbon in some way in any/all of 3 directions it could
definitely result in a good ribbon.

==== Andre's totally different version: ====
Meanwhile, Andre has a binary called mri_partial_ribbon/mri_partial_ribbon.c which doesn't make use of the distance transforms at all. It also has the Tosa's subtle hippocampal adjustments which he mentioned in the last email. And this calculates both hemisphere's ribbon in the same routine mriflood.c:MRISpartialribbon().

It basically floods outside the inner shell, floods inside the outershell and finds the intersection of it ( MRIbitwiseand() )

He uses MRISpartialshell() and MRISpartialfloodoutside() to generate the shells and flooding.

As Andre says, the vtk algorithm and this algorithm don't have shifts, but this algorithm seems to be more liberal ( includes probably more voxels than it should ).

==== My version ====

Something along the lines of the VTK version with a custom OBBTree datastructure and inside outside test. See `/include/MRISOBBTree.h` and `/mris_volmask/mris_volmask.cpp` for more information.

== Deprecated ==

==== My version: ====
Essentially, I changed the non-vtk version to include partial voxeling. I replaced MRISfillInterior() with MRISpartialfillInterior() which called MRISpartialshell() and MRISpartialfloodoutside() ( very similar to MRISpartialribbon() algorithm of Andre )

I also included a shift by one voxel in the z direction in MRISpartialshell() and it gives a pretty good ribbon, visually.

With all the information, here are the results again,

{{{
setenv SUBJECTS_DIR /autofs/space/rainbow_011/users/nicks/ribbon/
}}}

non-vtk:
{{{
tkmedit bert lh.ribbon.novtk.mgz -surface lh.pial
}}}

vtk:
{{{
tkmedit bert lh.ribbon.vtk.mgz -surface lh.pial
}}}

andre's mri_partial_ribbon:
{{{
tkmedit bert ribbon_andre.mgz -surface lh.pial
}}}

using MRISpartialfillInterior with shift:
{{{
tkmedit bert lh.ribbon.shift.mgz -surface lh.pial
}}}
