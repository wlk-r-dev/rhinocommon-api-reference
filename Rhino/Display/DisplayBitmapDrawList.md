# DisplayBitmapDrawList

DisplayBitmapDrawList
DisplayBitmapDrawList class

### Derived Classes:

Namespace: Rhino.Display

## Constructors (1)

DisplayBitmapDrawList()

## Properties (3)

BoundingBox
MaximumCachedSortLists
Maximum number of cached sort order index lists stored on this class. Default is 10, but depending on the number of points in this list you may get better performance by setting this value to a certain percentage of the point count.
SortAngleTolerance
Angle in radians used to determine if an index list is "parallel enough" to a viewports camera angle. Default is 0.0873 radians (5 degrees)

## Methods (4)

SetPoints(IEnumerable<Point3d> points, IEnumerable<Color> colors)
SetPoints(IEnumerable<Point3d> points,Color blendColor)
SetPoints(IEnumerable<Point3d> points)
Sort(Vector3d cameraDirection)
