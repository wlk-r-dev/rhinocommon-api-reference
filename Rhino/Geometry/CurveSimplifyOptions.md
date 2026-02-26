# CurveSimplifyOptions

CurveSimplifyOptions
CurveSimplifyOptions enum
Enumerates the options to use when simplifying a curve.

### Derived Classes:

Namespace: Rhino.Geometry
Available since: 5.0
Values (8)
None = 0
No option is specified.
SplitAtFullyMultipleKnots = 1
Split NurbsCurves at fully multiple knots. Effectively turning single NURBS segments with kinks into multiple segments.
RebuildLines = 2
Replace linear segments with LineCurves.
RebuildArcs = 4
Replace partially circular segments with ArcCurves.
RebuildRationals = 8
Replace rational NURBS curve with constant weights with an equivalent non-rational NurbsCurve.
AdjustG1 = 16
Adjust segments that are G1 to each other. Segments might only be G1 within tolerance. This can affect downstream operations, such as offsetting. So, if G1 within tolerance, adjust segments so to be exactly G1.
Merge = 32
Merge adjacent co-linear lines or co-circular arcs or combine consecutive line segments into a polyline.
All = SplitAtFullyMultipleKnots | RebuildLines | RebuildArcs | RebuildRationals | AdjustG1 | Merge
Implies all of the simplification functions will be used.
