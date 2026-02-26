# AreaMassProperties

AreaMassProperties
AreaMassProperties class
Contains static initialization methods and allows access to the computed metrics of area, area centroid and area moments in closed planar curves, in meshes, in surfaces, in hatches and in boundary representations.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

AreaMassProperties()
Initializes a new instance of the AreaMassProperties class

## Properties (20)

Area
Gets the area solution.
AreaError
Gets the uncertainty in the area calculation.
Centroid
Gets the area centroid in the world coordinate system.
CentroidCoordinatesMomentsOfInertia
Moments of inertia with respect to centroid coordinate system. X = integral of ((y-y0)^2 + (z-z0)^2) dm Y = integral of ((z-z0)^2 + (x-x0)^2) dm Z = integral of ((z-z0)^2 + (y-y0)^2) dm where (x0,y0,z0) = centroid.
CentroidCoordinatesMomentsOfInertiaError
Uncertainty in centroid coordinates moments of inertia calculation.
CentroidCoordinatesProductMoments
Product moments with respect to centroid coordinate system.
CentroidCoordinatesProductMomentsError
Uncertainty in product moments with respect to centroid coordinate system.
CentroidCoordinatesRadiiOfGyration
Radii of gyration with respect to centroid coordinate system. X = sqrt(integral of ((y-y0)^2 + (z-z0)^2) dm/M) Y = sqrt(integral of ((z-z0)^2 + (x-x0)^2) dm/M) Z = sqrt(integral of ((z-z0)^2 + (y-y0)^2) dm/M) where (x0,y0,z0) = centroid.
CentroidCoordinatesSecondMoments
Second moments with respect to centroid coordinate system. X = integral of (x-x0)^2 dm Y = integral of (y-y0)^2 dm Z = integral of (z-z0)^2 dm where (x0,y0,z0) = centroid.
CentroidCoordinatesSecondMomentsError
Uncertainty in centroid coordinates second moments calculation.
CentroidError
Gets the uncertainty in the centroid calculation.
WorldCoordinatesFirstMoments
Returns the world coordinate first moments if they were able to be calculated. X is integral of "x dm" over the area Y is integral of "y dm" over the area Z is integral of "z dm" over the area.
WorldCoordinatesFirstMomentsError
Uncertainty in world coordinates first moments calculation.
WorldCoordinatesMomentsOfInertia
The moments of inertia about the world coordinate axes. X = integral of (y^2 + z^2) dm Y = integral of (z^2 + x^2) dm Z = integral of (z^2 + y^2) dm.
WorldCoordinatesMomentsOfInertiaError
Uncertainty in world coordinates moments of inertia calculation.
WorldCoordinatesProductMoments
Returns the world coordinate product moments if they were able to be calculated. X is integral of "xy dm" over the area Y is integral of "yz dm" over the area Z is integral of "zx dm" over the area.
WorldCoordinatesProductMomentsError
Uncertainty in world coordinates second moments calculation.
WorldCoordinatesRadiiOfGyration
Radii of gyration with respect to world coordinate system. X = sqrt(integral of (y^2 + z^2) dm/M) Y = sqrt(integral of (z^2 + x^2) dm/M) Z = sqrt(integral of (z^2 + y^2) dm/M)
WorldCoordinatesSecondMoments
Returns the world coordinate second moments if they were able to be calculated. X is integral of "xx dm" over the area Y is integral of "yy dm" over the area Z is integral of "zz dm" over the area.
WorldCoordinatesSecondMomentsError
Uncertainty in world coordinates second moments calculation.

## Methods (18)

CentroidCoordinatesPrincipalMoments(Double x, out Vector3d xaxis,Double y, out Vector3d yaxis,Double z, out Vector3d zaxis)
Calculates the eigenvalues and eigenvectors of the moments matrix with respect to centroid coordinates.
CentroidCoordinatesPrincipalMomentsOfInertia(Double x, out Vector3d xaxis,Double y, out Vector3d yaxis,Double z, out Vector3d zaxis)
Calculates the principal moments of inertia and principal axes with respect to centroid coordinates.
Compute(Brep brep,Boolean area,Boolean firstMoments,Boolean secondMoments,Boolean productMoments,Double relativeTolerance,Double absoluteTolerance)
Compute the AreaMassProperties for a single Brep.
Compute(Brep brep,Boolean area,Boolean firstMoments,Boolean secondMoments,Boolean productMoments)
Compute the AreaMassProperties for a single Brep.
Compute(Brep brep)
Computes an AreaMassProperties for a brep.
Compute(Curve closedPlanarCurve,Double planarTolerance)
Computes an AreaMassProperties for a closed planar curve.
Compute(Curve closedPlanarCurve)
Computes an AreaMassProperties for a closed planar curve.
Compute(Hatch hatch)
Computes an AreaMassProperties for a hatch.
Compute(IEnumerable<GeometryBase> geometry,Boolean area,Boolean firstMoments,Boolean secondMoments,Boolean productMoments)
Computes the AreaMassProperties for a collection of geometric objects. At present only Breps, Surfaces, Meshes and Planar Closed Curves are supported.
Compute(IEnumerable<GeometryBase> geometry)
Computes the Area properties for a collection of geometric objects. At present only Breps, Surfaces, Meshes and Planar Closed Curves are supported.
Compute(Mesh mesh,Boolean area,Boolean firstMoments,Boolean secondMoments,Boolean productMoments)
Compute the AreaMassProperties for a single Mesh.
Compute(Mesh mesh)
Computes an AreaMassProperties for a mesh.
Compute(Surface surface,Boolean area,Boolean firstMoments,Boolean secondMoments,Boolean productMoments)
Compute the AreaMassProperties for a single Surface.
Compute(Surface surface)
Computes an AreaMassProperties for a surface.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
WorldCoordinatesPrincipalMoments(Double x, out Vector3d xaxis,Double y, out Vector3d yaxis,Double z, out Vector3d zaxis)
Calculates the eigenvalues and eigenvectors of moments matrix in world coordinates.
WorldCoordinatesPrincipalMomentsOfInertia(Double x, out Vector3d xaxis,Double y, out Vector3d yaxis,Double z, out Vector3d zaxis)
Calculates the principal moments of inertia and principal axes with respect to world coordinates.
