# MeshFaceList

MeshFaceList
MeshFaceList class
Provides access to the faces and Face related functionality of a Mesh.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (5)

Capacity
Gets or sets the total number of mesh triangles and quads the internal data structure can hold without resizing.
Count
Gets or sets the number of mesh faces. When getting this can includes invalid faces.
Item
Returns the mesh face at the given index.
QuadCount
Gets the number of faces that are valid quads (4 corners).
TriangleCount
Gets the number of faces that are valid triangles (3 corners).

## Methods (40)

AddFace(MeshFace face)
Appends a new mesh face to the end of the mesh face list.
AddFace(Int32 vertex1,Int32 vertex2,Int32 vertex3,Int32 vertex4)
Appends a new quadrangular face to the end of the mesh face list.
AddFace(Int32 vertex1,Int32 vertex2,Int32 vertex3)
Appends a new triangular face to the end of the mesh face list.
AddFaces(IEnumerable<MeshFace> faces)
Appends a list of faces to the end of the mesh face list.
AdjacentFaces(Int32 faceIndex)
Gets all faces that share a topological edge with a given face.
Clear()
Clears the Face list on the mesh.
ConvertNonPlanarQuadsToTriangles(Double planarTolerance,Double angleToleranceRadians,Int32 splitMethod)
Splits non-planar quads into two triangles based on given parameters.
ConvertQuadsToTriangles()
Splits all quads along the short diagonal.
ConvertTrianglesToQuads(Double angleToleranceRadians,Double minimumDiagonalLengthRatio)
Joins adjacent triangles into quads if the resulting quad is 'nice'.
CullDegenerateFaces()
Attempts to removes degenerate faces from the mesh.
Degenerate faces are faces that contains such a combination of indices, that their final shape collapsed in a line or point.
Before returning, this method also attempts to repair faces by juggling vertex indices.
DeleteFaces(IEnumerable<int> faceIndexes,Boolean compact)
Removes a collection of faces from the mesh without affecting the remaining geometry.
DeleteFaces(IEnumerable<int> faceIndexes)
Removes a collection of faces from the mesh without affecting the remaining geometry.
Destroy()
Releases all memory allocated to store faces. The list capacity will be 0 after this call.
Subsequent calls can add new items.
ExtractDuplicateFaces()
Extracts, or removes, duplicate faces.
ExtractFaces(IEnumerable<int> faceIndices)
Extracts, or removes, faces.
GetClashingFacePairs(Int32 maxPairCount)
Gets an array of pairs of mesh faces that clash.
GetConnectedFaces(Int32 faceIndex,Double angleRadians,Boolean greaterThanAngle)
Find all connected face indices where adjacent face normals meet the criteria of angleRadians and greaterThanAngle
GetConnectedFaces(Int32 faceIndex)
Find all connected face indices
GetConnectedFacesToEdges(Int32 startFaceIndex,Boolean treatNonmanifoldLikeUnwelded)
Uses startFaceIndex and finds all connected face indexes up to unwelded or naked edges. If treatNonmanifoldLikeUnwelded is True then non-manifold edges will be considered as unwelded or naked
GetDuplicateFaces()
Finds all of the duplicate faces.
GetEnumerator()
Gets an enumerator that yields all faces in this collection.
GetFace(Int32 index)
Returns the mesh face at the given index.
GetFaceAspectRatio(Int32 index)
Returns the mesh face at the given index.
GetFaceBoundingBox(Int32 faceIndex)
Gets the bounding box of a face.
GetFaceCenter(Int32 faceIndex)
Gets the center point of a face.
For a triangular face, this is the centroid or barycenter.
For a quad, this is the average of four comer points.
GetFaceVertices(Int32 faceIndex, out Point3f a, out Point3f b, out Point3f c, out Point3f d)
Gets the 3D location of the vertices forming a face.
GetTopologicalVertices(Int32 faceIndex)
Gets the topology vertex indices of a face.
GetZeroAreaFaces(Int32[] whollyDegenerateFaces,Int32[] partiallyDegenerateFaces)
Examines and adds face indexes to whollyDegenerateFaces if the face is a triangle with zero area or a quad both triangles have zero area. Face indexes are added to partiallyDegenerateFaces when a quad has one triangle with zero area.
HasNakedEdges(Int32 faceIndex)
Returns True if at least one of the face edges are not topologically connected to any other faces.
Insert(Int32 index, MeshFace face)
Inserts a mesh face at a defined index in this list.
IsHidden(Int32 faceIndex)
Gets a value indicating whether a face is hidden.
A face is hidden if, and only if, at least one of its vertices is hidden.
MergeAdjacentFaces(Int32 edgeIndex)
Merges two triangular mesh faces that share an edge into one quadrangular face.
RemoveAt(Int32 index,Boolean compact)
Removes a face from the mesh.
RemoveAt(Int32 index)
Removes a face from the mesh.
RemoveZeroAreaFaces(Int32 fixedFaceCount)
Deletes or fixes mesh faces that have zero area.
SetFace(Int32 index, MeshFace face)
Sets a face at a specific index of the mesh.
SetFace(Int32 index,Int32 vertex1,Int32 vertex2,Int32 vertex3,Int32 vertex4)
Sets a quadrangular face at a specific index of the mesh.
SetFace(Int32 index,Int32 vertex1,Int32 vertex2,Int32 vertex3)
Sets a triangular face at a specific index of the mesh.
ToIntArray(Boolean asTriangles, ref List<int> replacedIndices)
Copies all of the faces to a linear array of indices. Clean-up of vertex indices if replacedIndices is a valid List<int>
ToIntArray(Boolean asTriangles)
Copies all of the face indices to a linear array of indices per face. Note that this includes indices from invalid faces too.
