# RenderPrimitiveList

RenderPrimitiveList
RenderPrimitiveList class

### Derived Classes:

Namespace: Rhino.Render

## Properties (3)

Count
Number of meshes in this list
RhinoObject
The Rhino object associated with this list
UseObjectsMappingChannels
Returns True if the texture mapping will be taken from the Rhino object otherwise; the texture mapping will use the texture coordinates on the mesh only.

## Methods (24)

Add(Box box, RenderMaterial material)
Add primitive box and material.
Add(Cone cone, Plane truncation, RenderMaterial material)
Add primitive cone and material.
Add(IEnumerable<Mesh> meshes, RenderMaterial material)
Add(Mesh mesh, RenderMaterial material, Transform t)
Add mesh and material.
Add(Mesh mesh, RenderMaterial material)
Add mesh and material.
Add(PlaneSurface plane, RenderMaterial material)
Add primitive plane and material.
Add(Sphere sphere, RenderMaterial material)
Add primitive sphere and material.
AutoDeleteMaterialsOn()
AutoDeleteMeshesOn()
Clear()
Remove all primitives from this list
ConvertMeshesToTriangles()
Convert mesh quad faces to triangle faces.
Dispose()
GetInstanceTransform(Int32 index)
Material(Int32 index)
Call this method to get the render material associated with the mesh at the specified index. Will return None if there is no material associated with the requested mesh.
Mesh(Int32 index)
Get the mesh for the primitive at the specified index. If the item at this index is a primitive type other than a mesh then it mesh representation is returned.
MeshInstance(Int32 index, out Transform instance_transform)
Get the mesh for the primitive at the specified index. If the item at this index is a primitive type other than a mesh then it mesh representation is returned.
PrimitiveType(Int32 index)
Type of primitive object at this index.
SetInstanceTransform(Int32 index, Transform xform)
ToMaterialArray()
Call this method to see if there are any RenderMaterials associated with the meshes. Each primitive can optionally have a RenderMaterial associated with it, if the RenderMaterial is None then check for a RhinoObject.RenderMaterial.
ToMeshArray()
Call this method to get a array of meshes, all primitives will get meshed and the meshes will get included in the returned array.
TryGetBox(Int32 index, out Box box)
Call this method to get a box at the specified index.
TryGetCone(Int32 index, out Cone cone, out Plane truncation)
Call this method to get a box at the specified index.
TryGetPlane(Int32 index, out PlaneSurface plane)
Call this method to get a box at the specified index.
TryGetSphere(Int32 index, out Sphere sphere)
Call this method to get a box at the specified index.
