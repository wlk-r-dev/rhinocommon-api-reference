# Mesh

Mesh
Mesh class
Representation of ChangeQueue Mesh

### Derived Classes:

Namespace: Rhino.Render.ChangeQueue

## Properties (7)

Attributes
Get object attributes of object associated to this mesh. This will be possible only after returning True from ChangeQueue.ProvideOriginalObject()
Mapping
Get the mapping for this mesh.
Mappings
Get the mapping channels for this mesh
Object
Get a copy of the original RhinoObject this Mesh is created from. Possible only after return True from ChangeQueue.ProvideOriginalObject(). Access this only with a using(var o = mesh.Object) {} construct. Note that the object is free floating, i.e. not part of a document.
OcsTransform
OCS Transform for the MeshInstance - this is the Object Coordinate System texture mapping transformation set in the texture mapping properties dialog. (identity means no OCS, potentially just simple WCS/WCS Box)
SingleMapping
Get texture mapping info as single mapping
SingleMesh
Get the single mesh.

## Methods (2)

GetMeshes()
Get a SimpleArrayMeshPointer containing all meshes for the related Mesh Since Rhino 8.0, this function only ever returns a single mesh. Use the Mesh property to get this single mesh.
Id()
Get the Object Guid this mesh is for.
