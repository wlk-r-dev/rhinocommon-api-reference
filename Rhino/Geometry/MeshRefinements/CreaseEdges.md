# CreaseEdges

CreaseEdges
CreaseEdges enum
Defines the way naked edges are handled.

### Derived Classes:

Namespace: Rhino.Geometry.MeshRefinements
Available since: 6.8
Values (4)
NakedFixed = 0
Naked edges will not move or be modified.
NakedSmooth = 1
The naked edge will tend toward a spline.
CornerFixedOtherCreased = 2
Corners (2-sided vertices) will be fixed, while other naked vertices will tend toward a spline.
Auto = 3
Unwelded vertices become creases, and welded are smooth.
