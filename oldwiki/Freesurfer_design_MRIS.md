#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:


'''See also''' [[Freesurfer_design]]

''Author: Bevin Brett''

The MRIS manipulation is spread over approximatedly 80K lines of source code.
The following needs to be expanded to cover a lot more of it.

The central structure is the structure '''typedef struct MRIS_SURFACE { ... } MRIS;'''.   It describes a triangularly tessellated surface.

The MRIS is initially created with mris->nvertices vertexs, and mris->nfaces faces.  The vertexs are not initially connected.  There can be room reserved to quickly add more in the future.
Call '''void MRISctr(MRIS *mris, int max_vertices, int max_faces, int nvertices, int nfaces);''' et. al. to create and delete MRIS.

Vertexs are best referenced by their index in the mris->vertices array - known as the vno.  Faces similarly by their fno.  You should almost always pass or store the MRIS* and the vno or fno, rather than the VERTEX* or FACE* pointer.

Such a surface has several tiers of data and manipulation.

== ripflag ==
As a surface is created and deformed, new vertices, faces, and edges are added. These additions invalidate results that has the previous shape as input. Also vertices and faces need to be removed.  Removal is done by setting their '''ripflag''' to true.  Code which is processing the surface should ignore such vertices and faces.  Any cached calculations about the surface should be invalidated.  Ripped vertice's edges should be ignored.  When convenient, these ripped entities are removed from the surface.

Many of the fields in the MRIS include data from the ripped entities before they were ripped.  '''nvertices''' and '''nfaces''' include the ripped ones, the '''vnum''' count of edges leaving a vertex include the ripped ones, the '''v2num''' and '''v3num''' count of neighbors include the ripped ones, etc.   These fields should be recalculated if ripping might have happened between when they were computed and when they are used.

== The topology - mrisurf_topology.c ==
The topology is concerned only with the existent and interconnections of the vertices and faces.  An edge is represented solely by entries in each vertex indicating its edge-connected neighbours.  There is an EDGE structure, but it is not used by the mrisurf_topology.c code.  There are many details that coordinate the vertexs, faces, and edges.  '''bool mrisCheckVertexVertexTopology()''' does some consistency checking of these.

Each vertex has vno's of its immediate neighbours.  '''void mrisAddEdge(...)''' creates these.

Each face has the vno's of 3 vertexs, in a circular list.  The order in the list is important, because it provides an orientation to the face - which side is facing into the volume within the surface  and which is facing out.  Faces are defined by calling either
'''void mrisAttachFaceToEdges   (MRIS* mris, int fno, int vno1, int vno2, int vno3)''' or
'''void mrisAttachFaceToVertices(MRIS* mris, int fno, int vno1, int vno2, int vno3)'''.  The later will add edges between the vno's if necessary, the former assumes they exist.

=== Can a face have multiple identical vertices? ===
When a triangular tessellation is written as a quad tessellation file, the triangle is represented as a {v0, v1, v1, v2} quad.  The older code incorrectly wrote out consecutive pairs of triangle faces as though they were a quad - even if they were completely unrelated to each other, and then read them back as two triangles all the time when sometimes the vertexs were not unique

When this is read back, quads are now transformed into zero, one, or two triangles - either {v0,v1,v2}, {v1,v2,v3}, or both depending on whether the vertexs within the triangle are distinct.
This is a problem with the definition of the VERTEX.n[] vectors - within each VERTEX is f[] and n[] vectors which are supposed to contain each of the FACE fno that the VERTEX is part of, and the FACE.v[index] of the vno.  To represent the above, the VERTEX.f[] would need multiple entries containing the fno, with the corresponding VERTEX.n[] entries containing the various indexs of the FACE.v[index] for the vno.

It also creates huge numbers of zero-area bad-norm faces.

It also ruins the Euler formula (V + F - E = 2) because it allows the creation of more faces without the creation of more vertices.

It also leads to the question of whether an edge can start and end at the same vertex.  This also ruins the Euler formula.

For these reasons, there are asserts that a face's vertex's must be distinct, and a vertex-vertex edge must connect distinct vertexs.

=== mrisCheckVertexVertexTopology(mris) and mrisCheckVertexFaceTopology(mris) ===
These macros check many of the topology rules, but not the contents of the neighbor sets.
Obviously this is expensive, so for performance reasons they are passed the file and line number of their invocation and only sometimes do the check.
The current code is doing an exponential back-off after the first few calls from a source location.

Calls to these are sprinkled through the sources near some of the places '''vtotal''' is being set, and more need to be added.

They have found several places where the topology fields were not being correctly maintained.

=== Testing reading and writing ===
'''utils/test/test_TriangleFile_readWrite''' uses all supported formats to write and read a simple and a large icosahedron surface, and runs the read MRIS through '''mrisCheckVertexVertexTopology()'''.  It also checks the number of vertexs and faces are correct.

=== Copying the topology ===
Later code needs to create new surfaces by copying some subset of an existing surface - by removing some of the vertices and faces and edges.  If none are removed, then it is a copy.
The vno and fno of an abstract vertex can change during this copy.  The copy is done by

 MRIS* MRIScreateWithSimilarTopologyAsSubset(
    MRIS_const * src,
    size_t       nvertices,     // the mapToDstVno entries must each be less than this
    int const*   mapToDstVno,   // src->nvertices entries, with the entries being -1 (vertex should be ignored) or the vno within the dst surface the face maps to
    size_t       nfaces,        // the mapToDstFno entries must each be less than this
    int const*   mapToDstFno)

which, depending on the maps, can do a simple copy, a shuffling copy, an subset copy that preserves the vno and fno, or a subset copy that rearranges - e.g. compacts - them.  It does not yet support merging vertexs, because it does not know how to delete or merge faces that this would effect.


A work-in-progress will be to replace the other copying code with uses of this.  To facilitate ripping a set of vertexs and faces, maps that do this can be created by calling

  void MRIScreateSimilarTopologyMapsForNonripped(
    MRIS_const * src,
    size_t     * pnvertices,     // the mapToDstVno entries must each be less than this
    int const* * pmapToDstVno,   // src->nvertices entries, with the entries being -1 (vertex should be ignored) or the vno within the dst surface the face maps to
    size_t     * pnfaces,        // the mapToDstFno entries must each be less than this
    int const* * pmapToDstFno    // src->nfaces entries, with the entries being -1 (face should be ignored) or the fno within the dst surface the face maps to
    )

=== Neighbourhoods ===
In addition to a vertex's immediate neighbours, it also has vno's of nearby neighbours that can be reached by following a few links.  These vno's are in '''vertex->v[*]''' and the counts are in '''vertex->vnum ->v2num ->v3num'''.  '''vnum''' is the length of the head of the '''-v''' containing immediate neighbours, '''v2num''' is the length of the head containing immediate (1-link) neighbours followed by 2-link neighbours.  etc.

There are at least 5 different algorithms that computed these, some  by following just vertexs and some that use the faces. '''MRISfindNeighborsAtVertex(MRIS * const mris, int const vno)''' should become the major function, but MRISsampleDistances needs to be considered also.

'''vertex.nsize''' is being replaced with
 * '''vertex.nsizeMax'''
 * '''vertex.nsizeCur''' shows which of '''vnum''', '''v2num''' etc. is currently in '''vtotal'''.  MRISsampleDistances makes '''vtotal''' go beyond vertex.nsizeCur and uses the extra elements in vertex.v,.dist,.dist_orig for its caller's purposes.   For this reason, when copying a vertex it is important that the max of the vertex.nsizeMax selected .vnum,.v2num,.v3num and .vtotal be used as the size of .v, .dist, and .dist_orig.

These counts include ripped vertices.  The '''vertex.v''' '''.dist''' and '''.dist_origin''' have at least '''vertex.nsizeMax''' elements in their arrays, but there may be more if '''.nsizeMax''' has been shrunk.   '''.nsizeMax''' is set when the neighborhood is calculated.   Since a sequence of actions might be
 1. calculate the links==3 neighbors, filling in vnum, v2num, v3num, vertex.v[012] and set v.nsizeCur and v.nsizeMax to 3
 1. rip a vertex
 1. calculate the links==1 neighbors on the nearby vertices
it is possible that different vertices will have different '''nsizeMax''' values.

'''mris.nsize''' and '''mris.max_nsize''' both exist.   The former attempts to be that current '''vertex.nsizeCur''' for all the vertices but adding entities and ripping vertices can obsolete this.   Similarly '''max_nsize''' attempts to be the current '''vertex.nsizeMax''' for all, with the same caveats.

=== Problems with adding or removing vertices and edges ===

A vertex can not be removed when any faces or edges are referencing it.

An edge can not be removed when its vertexs are in the same face.

A face can be removed, provided that the vertexs are changed appropriately.
However the question remains, should the edge that this face required connecting the vertexs be removed once there are no faces requiring it?
Currently they are not - edges are NOT the edges of faces but the connectors of vertices.

But what about the neighbourhoods?   Clearly adding or removing an edge can invalidate the neighbourhood information of near-by vertexs.  I added code that detects whether any such change happened anywhere, but because the fields describing the neighbourhoods are accessed by data member fetches, only a few places currently check for the use of obsolete data.

The neighbourhoods currently are explicitly calculated for small link counts, but calculated on the fly for larger link counts.  That means that algorithms which create or remove edges may or may not see that change affecting the neighbourhood of nearby vertexs depending on exactly how nearby they are, and the order of visiting the nodes.  This will also badly affect the ability to parallelize algorithms!

=== Copying a subset of a tessellation ===


== The projection into a surface in 3D space ==

== Properties that are a consequence of that projection ==

== Additional properties ==

== Deforming the surface ==



== Repeatedly deforming the surface to maximize some property ==
