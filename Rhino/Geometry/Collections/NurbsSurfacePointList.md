# NurbsSurfacePointList

NurbsSurfacePointList
NurbsSurfacePointList class
Provides access to the control points of a NURBS surface.

### Derived Classes:

Namespace: Rhino.Geometry.Collections

## Properties (3)

CountU
Gets the number of control points in the U direction of this surface.
CountV
Gets the number of control points in the V direction of this surface.
PointSize
Returns the control point size, or the number of doubles per control point. For rational curves, PointSize = Surface.Dimension + 1. For non-rational curves, PointSize = Surface.Dimension.

## Methods (17)

EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
EpsilonEquals(NurbsSurfacePointList other,Double epsilon)
Check that all values in other are within epsilon of the values in this
GetControlPoint(Int32 u,Int32 v)
Gets the control point at the given (u, v) index.
GetGrevillePoint(Int32 u,Int32 v)
Gets the 2-D Greville point associated with the control point at the given (u, v) index.
GetPoint(Int32 u,Int32 v, out Point3d point)
Gets a world 3-D, or Euclidean, control point at the given (u, v) index. The 4-D representation is (x, y, z, 1.0).
GetPoint(Int32 u,Int32 v, out Point4d point)
Gets a homogeneous control point at the given (u, v) index, where the 4-D representation is (x, y, z, w). The world 3-D, or Euclidean, representation is (x/w, y/w, z/w).
GetWeight(Int32 u,Int32 v)
Gets the weight of a control point at the given (u, v) index. Note, if the surface is non-rational, the weight will be 1.0.
SetControlPoint(Int32 u,Int32 v, ControlPoint cp)
Sets the control point at the given (u, v) index.
SetControlPoint(Int32 u,Int32 v, Point3d cp)
Sets the control point at the given (u, v) index.
SetPoint(Int32 u,Int32 v, Point3d point,Double weight)
Sets a world 3-D, or Euclidean, control point and weight at a given index. The 4-D representation is (x*w, y*w, z*w, w).
SetPoint(Int32 u,Int32 v, Point3d point)
Sets a world 3-D, or Euclidean, control point at the given (u, v) index. The 4-D representation is (x, y, z, 1.0).
SetPoint(Int32 u,Int32 v, Point4d point)
Sets a homogeneous control point at the given (u, v) index, where the 4-D representation is (x, y, z, w). The world 3-D, or Euclidean, representation is (x/w, y/w, z/w).
SetPoint(Int32 u,Int32 v,Double x,Double y,Double z,Double weight)
Sets a homogeneous control point at the given (u, v) index, where the 4-D representation is (x, y, z, w). The world 3-D, or Euclidean, representation is (x/w, y/w, z/w).
SetPoint(Int32 u,Int32 v,Double x,Double y,Double z)
Sets a world 3-D, or Euclidean, control point at the given (u, v) index. The 4-D representation is (x, y, z, 1.0).
SetWeight(Int32 u,Int32 v,Double weight)
Sets the weight of a control point at the given (u, v) index. Note, if the surface is non-rational, it will be converted to rational.
UVNDirectionsAt(Int32 u,Int32 v, out Vector3d uDir, out Vector3d vDir, out Vector3d nDir)
Calculates the U, V, and N directions of a NURBS surface control point similar to the method used by Rhino's MoveUVN command.
ValidateSpacing(Double closeTolerance,Double stackTolerance, out IndexPair[] closeIndices, out IndexPair[] stackedIndices)
Simple check of distance between adjacent control points
