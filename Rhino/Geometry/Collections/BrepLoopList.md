# BrepLoopList

BrepLoopList
BrepLoopList class
Provides access to all the Loops in a Brep object.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (2)

Count
Gets the number of brep loops.
Item
Gets the BrepLoop at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

## Methods (5)

Add(BrepLoopType loopType, BrepFace face)
Create a new boundary loop on a face. After you get this BrepLoop, you still need to create the vertices, edges, and trims that define the loop.
Add(BrepLoopType loopType)
Create a new empty boundary loop. The new loop will not be part of a face and will not include any trim curves.
AddOuterLoop(Int32 faceIndex)
Create a new outer boundary loop that runs along the sides of the face's surface. All the necessary trims, edges, and vertices are created and added to the brep.
AddPlanarFaceLoop(Int32 faceIndex, BrepLoopType loopType, IEnumerable<Curve> boundaryCurves)
Add a planar trimming loop to a planar face
GetEnumerator()
Gets an enumerator that visits all edges.
