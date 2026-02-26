# MeshClash

MeshClash
MeshClash class
Represents a particular instance of a clash or intersection between two meshes.

### Derived Classes:

Namespace: Rhino.Geometry.Intersect

## Constructors (1)

MeshClash()
Initializes a new instance of the MeshClash class

## Properties (4)

ClashPoint
If valid, then the sphere centered at ClashPoint of ClashRadius distance intersects the clashing meshes.
ClashRadius
Gets the clash, or intersection, radius.
MeshA
Gets the first mesh.
MeshB
Gets the second mesh.

## Methods (7)

FindDetail(RhinoObject objA, RhinoObject objB,Double distance, MeshType meshType, MeshingParameters meshingParameters)
Finds all of the mesh faces on each of two Rhino objects that interfere within a clash distance. This function uses the object's mesh to calculate the interferences. Acceptable object types include: BrepObject, ExtrusionObject, MeshObject, and SubDObject.
FindDetail(RhinoObject objA, RhinoObject objB,Double distance)
Finds all of the mesh faces on each of two Rhino objects that interfere within a clash distance. This function uses the object's mesh to calculate the interferences. Acceptable object types include: BrepObject, ExtrusionObject, MeshObject, and SubDObject.
Search(IEnumerable<Mesh> setA, IEnumerable<Mesh> setB,Double distance,Int32 maxEventCount)
Searches for locations where the distance froma mesh in one setof meshes is less than distance toanother mesh in a second setof meshes.
Search(IEnumerable<RhinoObject> setA, IEnumerable<RhinoObject> setB,Double distance, MeshType meshType, MeshingParameters meshingParameters)
Searches for locations where the distance from a RhinoObject, in one set of objects, is less than the specified distance to another RhinoObject in a second set of objects. This function uses the object's mesh to calculate the interferences. Acceptable object types include: BrepObject, ExtrusionObject, MeshObject, and SubDObject.
Search(IEnumerable<RhinoObject> setA, IEnumerable<RhinoObject> setB,Double distance)
Searches for locations where the distance from a RhinoObject, in one set of objects, is less than the specified distance to another RhinoObject in a second set of objects. This function uses the object's mesh to calculate the interferences. Acceptable object types include: BrepObject, ExtrusionObject, MeshObject, and SubDObject.
Search(Mesh meshA, IEnumerable<Mesh> setB,Double distance,Int32 maxEventCount)
Searches the locations where the distance fromthe first meshtoa mesh in the second setof meshes is less than the provided value.
Search(Mesh meshA, Mesh meshB,Double distance,Int32 maxEventCount)
Searches the locations where the distance fromthe first meshtothe second mesh is less than the provided value.
