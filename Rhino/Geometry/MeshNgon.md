# MeshNgon

MeshNgon
MeshNgon class
Represents a mesh ngon. When retrieved from the Ngon property of a mesh, this contains faces that have edge valence strictly higher than 4. When retrieving Ngons from , this might contain also triangles and quads.

### Derived Classes:

Namespace: Rhino.Geometry

## Properties (4)

BoundaryVertexCount
Get the number of vertices in this ngon. <b>MeshNgon</b> about length information.
Empty
Gets an empty MeshNgon.
FaceCount
Get the number of faces in this ngon.
Item
Get a mesh vertex index from the ngon's vertex index list.

## Methods (9)

BoundaryVertexIndexList()
Get the outer boundary mesh vertex list of the ngon.
Vertices are sorted counterclockwise with respect to the direction of the face, although the degree by which vertex normals will respect this might vary.
CompareTo(MeshNgon otherNgon)
Compares this <b>MeshNgon</b> with otherNgon and returns a value of 1, 0, or -1.
Priority is for vertex count, then face count, then vertex index list values, then face index list values.
Create(IList<int> meshVertexIndexList, IList<int> meshFaceIndexList)
Constructs an ngon from lists of mesh vertex and face indexes.
Equals(MeshNgon otherNgon)
Determines if this ngon and otherNgon are identical.
Equals(Object otherObj)
Determines if otherObj is a MeshNgon and is identical to this ngon.
FaceIndexList()
Get the ngon's mesh face index list.
GetHashCode()
Returns a runtime-stable hash code for the current mesh ngon. You are not allowed to rely on persistence of this hash code in serialization, but for each instance of the application, this hash code will be the same for ngons with identical vertex and face lists.
Set(IList<int> meshVertexIndexList, IList<int> meshFaceIndexList)
Set the ngon vertex and face index lists.
ToString()
Returns a string representation for this <b>MeshNgon</b> . This is to provide a meaningful visualization of this structure and is subject to change in newer releases.

## Operators (2)

!=
Determines whether two <b>MeshNgon</b> structures have different values.
==
Determines whether two <b>MeshNgon</b> structures have equal values.
