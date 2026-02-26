# GetTorus

GetTorus
GetTorus class
Class provides user interface to define a torus.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetTorus()

## Properties (10)

AroundDirectionCount
The number of faces in the around direction.
AroundDirectionMinimumCount
The minimum number of faces in the around direction.
DefaultSize
Default radius or diameter (based on InDiameterMode)
FixInnerRadius
Second radius option. The first radius chosen sets the inner dimension of the torus and the second radius is constrained to be outside of the first radius.
InDiameterMode
Determines if the "size" value is representing a radius or diameter
InSecondDiameterMode
Second radius option. Determines if the second "size" value is representing a radius or diameter
PromptForMeshDensity
Set True if you are prompting for a mesh or subd torus.
SecondSize
Second radius or diameter (based on InSecondDiameterMode)
VerticalDirectionCount
The number of faces in the vertical direction.
VerticalDirectionMinimumCount
The minimum number of faces in the vertical direction.

## Methods (4)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Get(Torus torus)
Prompt for the getting of a torus.
GetMesh(Int32 verticalFaces,Int32 aroundFaces,Torus torus)
Prompt for the getting of a mesh torus.
