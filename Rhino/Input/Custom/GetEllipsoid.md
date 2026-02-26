# GetEllipsoid

GetEllipsoid
GetEllipsoid class
Class provides user interface to define an ellipsoid.

### Derived Classes:

Namespace: Rhino.Input.Custom
Available since: 7.0

## Constructors (1)

GetEllipsoid()

## Properties (4)

FirstPoint
Returns the first point. If in "from foci" mode, then this is the first foci point.
IsModeFromFoci
Indicates the ellipsoid was created from foci.
MarkFoci
Indicates the user wants the ellipsoid foci marked with point objects.
SecondPoint
Returns the second point. If in "from foci" mode, then this is the second foci point.

## Methods (5)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Get(NurbsSurface ellipsoid)
Prompt for the getting of an ellipsoid.
GetMesh(Int32 verticalFaces,Int32 aroundFaces,Mesh ellipsoid)
Prompt for the getting of a mesh ellipsoid.
GetMesh(Int32 verticalFaces,Int32 aroundFaces,Boolean quadCaps,Mesh ellipsoid)
Prompt for the getting of a mesh ellipsoid.
