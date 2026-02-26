# SubDCreationOptions.ConcaveCornerOption

SubDCreationOptions.ConcaveCornerOption
SubDCreationOptions.ConcaveCornerOption enum
Defines how concave corners are treated.

### Derived Classes:

Namespace: Rhino.Geometry
Values (3)
Unset = 0
The option is not set.
None = 1
No concave corners. In general, this is the best choice.
AtMeshCorner = 2
A concave subd corner will appear at input mesh boundary vertices where the corner angle >= MinimumConcaveCornerAngleRadians() and the number of edges the end at the vertex is >= MinimumConcaveCornerEdgeCount().
