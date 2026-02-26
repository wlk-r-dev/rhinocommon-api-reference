# SubDCreationOptions.ConvexCornerOption

SubDCreationOptions.ConvexCornerOption
SubDCreationOptions.ConvexCornerOption enum
Defines how convex corners are treated.

### Derived Classes:

Namespace: Rhino.Geometry
Values (3)
Unset = 0
The option is not set.
None = 1
No convex corners. In general,this is the best choice.
AtMeshCorner = 2
A convex subd corner will appear at input mesh boundary vertices where the corner angle <= MaximumConvexCornerAngleRadians() and the number of edges the end at the vertex is <= MaximumConvexCornerEdgeCount().
