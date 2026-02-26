# KnotStyle

KnotStyle
KnotStyle enum
Knot styles for NURBS curves and surfaces. If a knot vector meets the conditions of two styles, then the style with the lowest value is used.

### Derived Classes:

Namespace: Rhino.Geometry
Available since: 7.0
Values (6)
Unknown = 0
Unknown knot style
Uniform = 1
Uniform knots (ends not clamped).
QuasiUniform = 2
Uniform knots (clamped ends, degree >= 2).
PiecewiseBezier= 3
All internal knots have full multiplicity.
ClampedEnd = 4
Clamped end knots (with at least one interior non-uniform knot).
NonUniform = 5
Known to be none of the other styles
