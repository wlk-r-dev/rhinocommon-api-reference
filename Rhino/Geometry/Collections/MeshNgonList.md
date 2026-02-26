# MeshNgonList

MeshNgonList
MeshNgonList class
Provides access to the ngons and ngon-related functionality of a Mesh. See also the Rhino.Geometry.Mesh.Ngons property for Ngon functionality details.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (3)

Count
Gets or sets the number of mesh ngons.
Item
Returns the mesh ngon at the given index.
UnsignedCount
Gets or sets the number of mesh ngons.

## Methods (26)

AddNgon(MeshNgon ngon)
Appends a new ngon to the end of the mesh ngon list.
AddNgons(IEnumerable<MeshNgon> ngons)
Appends a list of ngons to the end of the mesh ngon list.
AddPlanarNgons(Double planarTolerance,Int32 minimumNgonVertexCount,Int32 minimumNgonFaceCount,Boolean allowHoles)
Add an ngon for each group of connected coplanar faces.
AddPlanarNgons(Double planarTolerance)
Add an ngon for each group of connected coplanar faces.
Clear()
Clears the Ngon list on the mesh.
GetEnumerator()
Gets an enumerator that yields all ngons in this collection.
GetNgon(Int32 index)
Returns the mesh ngon at the given index.
GetNgonBoundary(IEnumerable<int> ngonFaceIndexList)
Get a list of vertices that form the boundary of a face set. This is often use to get ngon boundaries.
GetNgonBoundingBox(MeshNgon ngon)
Gets the bounding box of an ngon.
GetNgonBoundingBox(Int32 index)
Gets the bounding box of an ngon.
GetNgonCenter(MeshNgon ngon)
Gets the center point of an ngon.
This the average of the corner points.
GetNgonCenter(Int32 index)
Gets the center point of an ngon.
This the average of the corner points.
GetNgonEdgeCount(Int32 index)
Gets the complete edge count of an ngon.
GetNgonOuterEdgeCount(Int32 index)
Gets the outer edge count of an ngon.
Insert(Int32 index, MeshNgon ngon)
Inserts a mesh ngon at a defined index in this list.
IsValid(Int32 index, TextLog textLog)
Tests an ngon to see if the vertex and face references are valid and pass partial boundary validity checks.
IsValid(Int32 index)
Tests an ngon to see if the vertex and face references are valid and pass partial boundary validity checks.
NgonBoundaryVertexList(MeshNgon ngon,Boolean bAppendStartPoint)
Get an ngon's boundary points.
NgonHasHoles(Int32 index)
Determines whether a ngon has holes.
NgonIndexFromFaceIndex(Int32 meshFaceIndex)
Returns the index of a mesh ngon the face belongs to.
Orientation(Int32 index,Boolean permitHoles)
Determine if the ngon's boundary orientation matches that of the set of faces it is made from.
RemoveAllNgons()
Removes all ngons from the mesh.
RemoveAt(Int32 index)
Removes an ngon from the mesh.
RemoveNgons(IEnumerable<int> indices)
Remove one or more ngons from the mesh.
ReverseOuterBoundary(Int32 index)
Reverse the order of the m_vi[] array for an ngon
SetNgon(Int32 index, MeshNgon ngon)
Set an ngon in this list.
