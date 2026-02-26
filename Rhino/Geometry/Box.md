# Box

Box
Box struct
Represents the value of a plane and three intervals in an orthogonal, oriented box that is not necessarily parallel to the world Y, X, Z axes.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (6)

Box(BoundingBox bbox)
Initializes a new Box that mimics a BoundingBox struct.
The orientation plane of the Box is coincident with the World XY plane.
Box(Box other)
Copy constructor.
Box(Plane basePlane, BoundingBox boundingbox)
Initializes a world aligned box from a base plane and a bounding box.
Box(Plane basePlane, GeometryBase geometry)
Initializes a box that contains a generic piece of geometry. This box will be aligned with an arbitrary plane.
Box(Plane basePlane, IEnumerable<Point3d> points)
Initializes the smallest box that contains a set of points.
Box(Plane basePlane, Interval xSize, Interval ySize, Interval zSize)
Initializes a new box from a base Plane and three Intervals.

## Properties (11)

Area
Gets the total surface area of this box.
BoundingBox
Gets the world axis aligned Bounding box for this oriented box.
Center
Gets the point that is in the center of the box.
Empty
Empty Box. Empty boxes are considered to be invalid.
IsValid
Gets the validity of this Box. Boxes are invalid when the base plane or any of the dimension intervals are invalid or decreasing.
Plane
Gets or sets the orientation plane for this Box.
Unset
Gets a Box whose base plane and axis dimensions are all Unset.
Volume
Gets the total volume of this box.
X
Gets or sets the Interval that describes the dimension of the Box along the orientation plane X-Axis. Otherwise known as the Width of the Box.
Y
Gets or sets the Interval that describes the dimension of the Box along the orientation plane Y-Axis. Otherwise known as the Depth of the Box.
Z
Gets or sets the Interval that describes the dimension of the Box along the orientation plane Z-Axis. Otherwise known as the Height of the Box.

## Methods (19)

ClosestPoint(Point3d point)
Finds the closest point on or in the Box. The box should be Valid for this to work.
Contains(BoundingBox box,Boolean strict)
Test a bounding box for Box inclusion.
Contains(BoundingBox box)
Test a bounding box for Box inclusion. This is the same as calling Contains(box,false)
Contains(Box box,Boolean strict)
Test a box for Box inclusion.
Contains(Box box)
Test a box for Box inclusion. This is the same as calling Contains(box,false)
Contains(Point3d point,Boolean strict)
Determines whether a point is included in this box.
Contains(Point3d point)
Determines whether a point is included in this box. This is the same as calling Contains(point,false)
EpsilonEquals(Box other,Double epsilon)
Check that all values in other are within epsilon of the values in this
FurthestPoint(Point3d point)
Finds the furthest point on the Box. The Box should be Valid for this to work properly.
GetCorners()
Gets an array of the 8 corner points of this box.
Inflate(Double amount)
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.
Inflate(Double xAmount,Double yAmount,Double zAmount)
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.
MakeValid()
Attempts to make the Box valid. This is not always possible.
PointAt(Double x,Double y,Double z)
Evaluates the box volume at the given unitized parameters.
The box has idealized side length of 1x1x1.
RepositionBasePlane(Point3d origin)
Repositions the origin of the Base plane for this box without affecting the physical dimensions.
ToBrep()
Constructs a brep representation of this box.
ToExtrusion()
Constructs an extrusion representation of this box.
Transform(Transform xform)
Transforms this Box using a Transformation matrix. If the Transform does not preserve Similarity, the dimensions of the resulting box cannot be trusted.
Union(Point3d point)
Constructs a union between this Box and the given point. This grows the box in directions so it contains the point.
