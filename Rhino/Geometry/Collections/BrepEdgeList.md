# BrepEdgeList

BrepEdgeList
BrepEdgeList class
Provides access to all the Edges in a Brep object.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (2)

Count
Gets the number of brep edges.
Item
Gets the BrepEdge at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

## Methods (12)

Add(BrepVertex startVertex, BrepVertex endVertex,Int32 curve3dIndex, Interval subDomain,Double edgeTolerance)
Create and add a new edge to this list
Add(BrepVertex startVertex, BrepVertex endVertex,Int32 curve3dIndex,Double edgeTolerance)
Create and add a new edge to this list
Add(Int32 curve3dIndex)
Create and add a new edge to this list
Add(Int32 startVertexIndex,Int32 endVertexIndex,Int32 curve3dIndex, Interval subDomain,Double edgeTolerance)
Create and add a new edge to this list
Add(Int32 startVertexIndex,Int32 endVertexIndex,Int32 curve3dIndex,Double edgeTolerance)
Create and add a new edge to this list
GetEnumerator()
Gets an enumerator that visits all edges.
MergeAllEdges(Double angleTolerance)
Merges all possible Brep edges. Edges across kinks cannot be merged. A pair of adjacent edges in a Brep are mergeable if the angle between them is less than tolerance and the valence of the shared vertex is 2.
MergeEdge(Int32 edgeIndex,Double angleTolerance)
Merge adjacent edges to a specified edge recursively. A pair of adjacent edges in a Brep are mergeable if the angle between them is less than tolerance and the valence of the shared vertex is 2.
RemoveNakedMicroEdges(Double tolerance,Boolean cleanUp)
Finds any naked edges with the same start and end vertex and an arc-length less than tolerance and attempts to remove them by removing trims and extending the adjacent to meet.
RemoveNakedMicroEdges(Double tolerance)
Finds any naked edges with the same start and end vertex and an arc-length less than tolerance and attempts to remove them by removing trims and extending the adjacent to meet.
SplitEdgeAtParameters(Int32 edgeIndex, IEnumerable<double> edgeParameters)
Splits an edge at the specified parameters.
SplitKinkyEdge(Int32 edgeIndex,Double kinkToleranceRadians)
Splits the edge into G1 pieces.
