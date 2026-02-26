# Silhouette

Silhouette
Silhouette class
Information about silhouette curves that are generated from geometry (surfaces, brep faces, meshes)

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

Silhouette()
Initializes a new instance of the Silhouette class

## Properties (3)

Curve
3D curve representing the shape of the silhouette.
GeometryComponentIndex
Gets the component index corresponding with this silhouette curve. This field is only set when the entire silhouette curve is part of some geometry component.
SilhouetteType
Gets the type of this silhouette curve.

## Methods (8)

Compute(GeometryBase geometry, SilhouetteType silhouetteType, Point3d perspectiveCameraLocation,Double tolerance,Double angleToleranceRadians, IEnumerable<Plane> clippingPlanes,CancellationToken cancelToken)
Compute silhouettes of a shape for a perspective projection.
Compute(GeometryBase geometry, SilhouetteType silhouetteType, Point3d perspectiveCameraLocation,Double tolerance,Double angleToleranceRadians)
Compute silhouettes of a shape for a perspective projection.
Compute(GeometryBase geometry, SilhouetteType silhouetteType, Vector3d parallelCameraDirection,Double tolerance,Double angleToleranceRadians, IEnumerable<Plane> clippingPlanes,CancellationToken cancelToken)
Compute silhouettes of a shape for a parallel projection.
Compute(GeometryBase geometry, SilhouetteType silhouetteType, Vector3d parallelCameraDirection,Double tolerance,Double angleToleranceRadians)
Compute silhouettes of a shape for a parallel projection.
Compute(GeometryBase geometry, SilhouetteType silhouetteType, ViewportInfo viewport,Double tolerance,Double angleToleranceRadians, IEnumerable<Plane> clippingPlanes,CancellationToken cancelToken)
Compute silhouettes of a shape for a specified projection.
Compute(GeometryBase geometry, SilhouetteType silhouetteType, ViewportInfo viewport,Double tolerance,Double angleToleranceRadians)
Compute silhouettes of a shape for a specified projection.
ComputeDraftCurve(GeometryBase geometry,Double draftAngle, Vector3d pullDirection,Double tolerance,Double angleToleranceRadians,CancellationToken cancelToken)
Computes draft curve silhouettes of a shape.
ComputeDraftCurve(GeometryBase geometry,Double draftAngle, Vector3d pullDirection,Double tolerance,Double angleToleranceRadians)
Computes draft curve silhouettes of a shape.
