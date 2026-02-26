# SubDEdgeList

SubDEdgeList
SubDEdgeList class
All edges in a SubD

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (1)

Count
Gets the number of SubD edges.

## Methods (6)

Add(SubDEdgeTag tag, SubDVertex v0, SubDVertex v1)
Add a new edge to the list.
Find(Int32 id)
Find an edge in this SubD with a given id
Find(UInt32 id)
Find an edge in this SubD with a given id
GetEnumerator()
Implementation of IEnumerable
SetEdgeTags(IEnumerable<int> edgeIndices, SubDEdgeTag tag)
Set edge tags for a list of edges. Useful for adding creases to SubDs
SetEdgeTags(IEnumerable<SubDEdge> edges, SubDEdgeTag tag)
Set edge tags for a list of edges. Useful for adding creases to SubDs
