# ShutLiningCurveInfo

ShutLiningCurveInfo
ShutLiningCurveInfo class
Contains shutlining curve information. This is used in Mesh.WithShutLining .

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

ShutLiningCurveInfo(Curve curve, double radius, int profile, bool pull, bool isBump, IEnumerable<Interval> curveIntervals, bool enabled)
Creates a new instance of the ShutLining curve information class.

## Properties (7)

Curve
The profile curve.
CurveIntervals
The parts of the curve to use as profiles.
Enabled
If true, this curve is active.
IsBump
True if profile constitutes a bump. See Rhino's Help for more information.
Profile
>The profile type.
Pull
True if the curve should be pulled.
Radius
The profile radius.
