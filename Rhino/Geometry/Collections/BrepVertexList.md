# BrepVertexList

BrepVertexList
BrepVertexList class
Provides access to all the Vertices in a Brep object

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (2)

Count
Gets the number of brep vertices.
Item
Gets the BrepVertex at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

## Methods (4)

Add()
Create and add a new vertex to this list
Add(Point3d point,Double vertexTolerance)
Create and add a new vertex to this list
AddPointOnFace(BrepFace face,Double s,Double t)
Adds a new point on face to the brep
GetEnumerator()
Gets an enumerator that visits all surfaces.
