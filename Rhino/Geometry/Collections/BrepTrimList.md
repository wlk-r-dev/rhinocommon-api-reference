# BrepTrimList

BrepTrimList
BrepTrimList class
Provides access to all the Trims in a Brep object

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (2)

Count
Gets the number of brep trims.
Item
Gets the BrepTrim at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

## Methods (11)

Add(BrepEdge edge,Boolean rev3d, BrepLoop loop,Int32 curve2dIndex)
Add a new trim that will be part of an inner, outer, or slit loop to the brep.
Add(Boolean rev3d, BrepEdge edge,Int32 curve2dIndex)
Add a new trim that will be part of an inner, outer, or slit loop to the brep
Add(Boolean rev3d, BrepLoop loop,Int32 curve2dIndex)
Add a new trim that will be part of an inner, outer, or slit loop to the brep
Add(Int32 curve2dIndex)
Add a new trim that will be part of an inner, outer, or slit loop to the brep.
AddCurveOnFace(BrepFace face, BrepEdge edge,Boolean rev3d,Int32 curve2dIndex)
Add a new curve on face to the brep
AddSingularTrim(BrepVertex vertex, BrepLoop loop, IsoStatus iso,Int32 curve2dIndex)
Add a new singular trim to the brep.
GetEnumerator()
Gets an enumerator that visits all edges.
MatchEnds()
Matches the endpoints of all trims in the Brep.
MatchEnds(BrepLoop loop)
Match the endpoints of all trims in a loop.
MatchEnds(BrepTrim trim0, BrepTrim trim1)
Match the end of a trim to the start of the next trim.
MatchEnds(Int32 trimIndex)
Match the endpoints of a trim to the next and previous trim.
