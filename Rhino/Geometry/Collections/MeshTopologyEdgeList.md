# MeshTopologyEdgeList

MeshTopologyEdgeList
MeshTopologyEdgeList class
Represents an entry point to the list of edges in a mesh topology.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (1)

Count
Gets the amount of edges in this list.

## Methods (15)

CollapseEdge(Int32 topologyEdgeIndex)
Replaces a mesh edge with a vertex at its center and update adjacent faces as needed.
EdgeLine(Int32 topologyEdgeIndex)
Gets the 3d line along an edge.
GetConnectedFaces(Int32 topologyEdgeIndex,Boolean[] faceOrientationMatchesEdgeDirection)
Gets indices of faces connected to an edge.
GetConnectedFaces(Int32 topologyEdgeIndex)
Gets indices of faces connected to an edge.
GetEdgeIndex(Int32 topologyVertex1,Int32 topologyVertex2)
Returns index of edge that connects topological vertices. returns -1 if no edge is found.
GetEdgesForFace(Int32 faceIndex,Boolean[] sameOrientation)
Gets indices of edges that surround a given face.
GetEdgesForFace(Int32 faceIndex)
Gets indices of edges that surround a given face.
GetTopologyVertices(Int32 topologyEdgeIndex)
Gets the two topology vertices for a given topology edge.
IsEdgeUnwelded(Int32 topologyEdgeIndex)
Determines if the mesh edge is unwelded, or if the mesh faces that share the edge have unique vertex indices.
IsHidden(Int32 topologyEdgeIndex)
Returns True if the topological edge is hidden. The mesh topology edge is hidden only if either of its mesh topology vertices is hidden.
IsNgonInterior(Int32 topologyEdgeIndex)
Returns True if the topological edge is an interior ngon edge
IsSwappableEdge(Int32 topologyEdgeIndex)
Determines if a mesh edge index is valid input for <b>SwapEdge</b> .
SplitEdge(Int32 topologyEdgeIndex, Point3d point)
Divides a mesh edge to create two or more triangles
SplitEdge(Int32 topologyEdgeIndex,Double t)
Divides a mesh edge to create two or more triangles
SwapEdge(Int32 topologyEdgeIndex)
If the edge is shared by two triangular face, then the edge is swapped.
