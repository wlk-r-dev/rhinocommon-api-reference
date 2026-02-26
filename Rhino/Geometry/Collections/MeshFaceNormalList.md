# MeshFaceNormalList

MeshFaceNormalList
MeshFaceNormalList class
Provides access to the Face normals of a Mesh.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (3)

Capacity
Gets or sets the total number of face normals the internal data structure can hold without resizing.
Count
Gets or sets the number of mesh face normals.
Item
Gets or sets the face normal at the given face index. The index must be valid or an IndexOutOfRangeException will be thrown.

## Methods (13)

AddFaceNormal(Double x,Double y,Double z)
Appends a face normal to the list of mesh face normals.
AddFaceNormal(Single x,Single y,Single z)
Appends a face normal to the list of mesh face normals.
AddFaceNormal(Vector3d normal)
Appends a face normal to the list of mesh face normals.
AddFaceNormal(Vector3f normal)
Appends a face normal to the list of mesh face normals.
Clear()
Clears the Face Normal list on the mesh.
ComputeFaceNormals()
Computes all the face normals for this mesh based on the physical shape of the mesh.
Destroy()
Releases all memory allocated to store face normals. The list capacity will be 0 after this call.
Subsequent calls can add new items.
GetEnumerator()
Gets an enumerator that yields all normals (vectors) in this collection.
SetFaceNormal(Int32 index,Double x,Double y,Double z)
Sets a face normal vector at an index using three double-precision numbers.
SetFaceNormal(Int32 index,Single x,Single y,Single z)
Sets a face normal vector at an index using three single-precision numbers.
SetFaceNormal(Int32 index, Vector3d normal)
Sets a face normal vector at an index using a single-precision vector.
SetFaceNormal(Int32 index, Vector3f normal)
Sets a face normal vector at an index using a single-precision vector.
UnitizeFaceNormals()
Unitizes all the existing face normals.
