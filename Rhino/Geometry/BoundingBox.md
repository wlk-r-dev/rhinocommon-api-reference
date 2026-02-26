# BoundingBox

BoundingBox
BoundingBox struct
Represents the value of two points in a bounding box defined by the two extreme corner points. This box is therefore aligned to the world X, Y and Z axes.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (4)

BoundingBox(double minX, double minY, double minZ, double maxX, double maxY, double maxZ)
Constructs a bounding box from numeric extremes.
BoundingBox(IEnumerable<Point3d> points, Transform xform)
Constructs a bounding box from a collection of points.
BoundingBox(IEnumerable<Point3d> points)
Constructs a bounding box from a collection of points.
BoundingBox(Point3d min, Point3d max)
Constructs a new bounding box from two corner points.

## Properties (9)

Area
Gets the area of this BoundingBox.
Center
Gets the point in the center of the bounding box.
Diagonal
Gets the diagonal vector of this BoundingBox. The diagonal connects the Min and Max points.
Empty
Gets an [Empty] bounding box. An Empty box is an invalid structure that has negative width.
IsValid
Gets a value that indicates whether or not this bounding box is valid. Empty boxes are not valid, and neither are boxes with unset points.
Max
Gets or sets the point in the maximal corner.
Min
Gets or sets the point in the minimal corner.
Unset
Gets a bounding box that has Unset coordinates for Min and Max.
Volume
Gets the volume of this BoundingBox.

## Methods (23)

ClosestPoint(Point3d point,Boolean includeInterior)
Finds the closest point on or in the bounding box.
ClosestPoint(Point3d point)
Finds the closest point on or in the bounding box.
Contains(BoundingBox box,Boolean strict)
Determines whether this bounding box contains another bounding box.
The user can choose how to treat bounding boxes with coincident surfaces.
Contains(BoundingBox box)
Determines whether this bounding box contains another bounding box.
This is the same as calling Contains(box,false).
Contains(Point3d point,Boolean strict)
Tests a point for BoundingBox inclusion.
Contains(Point3d point)
Tests a point for bounding box inclusion. This is the same as calling Contains(point, false)
Corner(Boolean minX,Boolean minY,Boolean minZ)
Gets one of the eight corners of the box.
FurthestPoint(Point3d point)
Finds the furthest point on the Box.
GetCorners()
Gets an array filled with the 8 corner points of this box.
See remarks for the return order.
GetEdges()
Gets an array of the 12 edges of this box.
Inflate(Double amount)
Inflates the box with equal amounts in all directions. Inflating with negative amounts may result in decreasing boxes.
Invalid boxes can not be inflated.
Inflate(Double xAmount,Double yAmount,Double zAmount)
Inflate the box with custom amounts in all directions. Inflating with negative amounts may result in decreasing boxes.
InValid boxes can not be inflated.
Intersection(BoundingBox a, BoundingBox b)
Computes the intersection of two bounding boxes.
IsDegenerate(Double tolerance)
Determines whether a bounding box is degenerate (flat) in one or more directions.
MakeValid()
Ensures that the box is defined in an increasing fashion along X, Y and Z axes. If the Min or Max points are unset, this function will not change the box.
PointAt(Double tx,Double ty,Double tz)
Evaluates the bounding box with normalized parameters.
The box has idealized side length of 1x1x1.
ToBrep()
Constructs a <b>Brep</b> representation of this bounding box.
ToString()
Constructs the string representation of this aligned bounding box.
Transform(Transform xform)
Updates this bounding box to be the smallest axis aligned bounding box that contains the transformed result of its 8 original corner points.
Union(BoundingBox a, BoundingBox b)
Returns a new BoundingBox that represents the union of boxes a and b.
Union(BoundingBox box, Point3d point)
Returns a new BoundingBox that represents the union of a bounding box and a point.
Union(BoundingBox other)
Updates this BoundingBox to represent the union of itself and another box.
Union(Point3d point)
Updates this BoundingBox to represent the union of itself and a point.
