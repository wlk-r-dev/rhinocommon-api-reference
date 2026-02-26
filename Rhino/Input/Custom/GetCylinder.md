# GetCylinder

GetCylinder
GetCylinder class
Class provides user interface to define a cylinder.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetCylinder()

## Properties (6)

BothSidesOption
Determine if the "both sides" option is enabled
Cap
Gets or sets whether or not the output should be capped.
CylinderConstraint
State of the cone/cylinder constraint option. When the cone/cylinder option is selected, the circle is being made as a base for a cone/cylinder. By default the vertical cone/cylinder option not available but is not selected. By default the "Vertical" option applies to VerticalCircle.
DefaultSize
Default radius or diameter (based on InDiameterMode)
Height
Height of cylinder
InDiameterMode
Determines if the "size" value is representing a radius or diameter

## Methods (5)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Get(Cylinder cylinder)
Prompt for the getting of a cylinder.
GetMesh(Int32 verticalFaces,Int32 aroundFaces,Cylinder cylinder)
Prompt for the getting of a mesh cylinder.
GetMesh(Int32 verticalFaces,Int32 aroundFaces,Int32 capStyle,Cylinder cylinder)
Prompt for the getting of a mesh cylinder.
