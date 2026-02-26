# GetSphere

GetSphere
GetSphere class
Class provides user interface to define a sphere.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetSphere()

## Properties (2)

DefaultSize
Default radius or diameter (based on InDiameterMode)
InDiameterMode
Determines if the "size" value is representing a radius or diameter

## Methods (4)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Get(Sphere sphere)
Prompt for the getting of a sphere.
GetMesh(ref MeshSphereStyle style,Int32 verticalFaces,Int32 aroundFaces,Int32 triangleSubdivisions,Int32 quadSubdivisions,Sphere sphere)
Prompt for the getting of a mesh sphere.
