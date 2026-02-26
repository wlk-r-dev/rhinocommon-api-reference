# HermiteSurface

HermiteSurface
HermiteSurface class
Create an ON_NurbsSurface satisfying Hermite interpolation conditions at a grid of points.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (2)

HermiteSurface()
Initializes a new <b>HermiteSurface</b> instance.
HermiteSurface(int uCount, int vCount)
Initializes a new <b>HermiteSurface</b> instance.

## Properties (3)

IsValid
Returns True if the all of values in all of the internal data structures contain valid values, False otherwise.
UCount
Gets the number of parameters in the "u" direction.
VCount
Gets the number of parameters in the "v" direction.

## Methods (14)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
PointAt(Int32 uIndex,Int32 vIndex)
Gets the interpolation point at the u,v parameter location.
SetPointAt(Int32 uIndex,Int32 vIndex, Point3d point)
Sets the interpolation point at the u,v parameter location.
SetTwistAt(Int32 uIndex,Int32 vIndex, Vector3d twist)
Set the twist direction (mixed second partial derivative) to interpolate at the u,v parameter location.
SetUParameterAt(Int32 index,Double parameter)
Sets the "u" parameter at an index. These parameters are strictly increasing.
SetUTangentAt(Int32 uIndex,Int32 vIndex, Vector3d tangent)
Set the "u" tangent direction (actually first derivative) to interpolate at the u,v parameter location.
SetVParameterAt(Int32 index,Double parameter)
Sets the "v" parameter at an index. These parameters are strictly increasing.
SetVTangentAt(Int32 uIndex,Int32 vIndex, Vector3d tangent)
Set the "v" tangent direction (actually first derivative) to interpolate at the u,v parameter location.
ToNurbsSurface()
Constructs a NURBS surface satisfying the Hermite interpolation conditions.
TwistAt(Int32 uIndex,Int32 vIndex)
Get the twist direction (mixed second partial derivative) to interpolate at the u,v parameter location.
UParameterAt(Int32 index)
Gets the "u" parameter at an index. These parameters are strictly increasing.
UTangentAt(Int32 uIndex,Int32 vIndex)
Get the "u" tangent direction (actually first derivative) to interpolate at the u,v parameter location.
VParameterAt(Int32 index)
Gets the "v" parameter at an index. These parameters are strictly increasing.
VTangentAt(Int32 uIndex,Int32 vIndex)
Get the "v" tangent direction (actually first derivative) to interpolate at the u,v parameter location.
