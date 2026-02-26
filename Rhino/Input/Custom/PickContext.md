# PickContext

PickContext
PickContext class
Utility for determining if objects are picked

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

PickContext()

## Properties (7)

GetObjectUsed
PickGroupsEnabled
True if GroupObjects should be added to the pick list
PickLine
pick chord starts on near clipping plane and ends on far clipping plane.
PickMode
PickStyle
SubObjectSelectionEnabled
True if the user had activated sub-object selection
View
This view can be a model view or a page view. When view is a page view, then you need to distinguish between the viewports MainViewport() and ActiveViewport(). When m_view is a model view, both MainViewport() and ActiveViewport() return the world view's viewport.

## Methods (14)

Dispose()
Dispose(Boolean disposing)
PickFrustumTest(BezierCurve bezier,Double t,Double depth,Double distance)
PickFrustumTest(BoundingBox box,Boolean boxCompletelyInFrustum)
Fast test to check if a bounding box intersects a pick frustum.
PickFrustumTest(Line line,Double t,Double depth,Double distance)
PickFrustumTest(Mesh mesh, MeshPickStyle pickStyle,Point3d hitPoint,Point2d hitSurfaceUV,Point2d hitTextureCoordinate,Double depth,Double distance, out MeshHitFlag hitFlag,Int32 hitIndex)
Utility for picking meshes
PickFrustumTest(Mesh mesh, MeshPickStyle pickStyle,Point3d hitPoint,Double depth,Double distance, out MeshHitFlag hitFlag,Int32 hitIndex)
Utility for picking meshes
PickFrustumTest(NurbsCurve curve,Double t,Double depth,Double distance)
PickFrustumTest(Point3d point,Double depth,Double distance)
Utility for picking 3d point
PickFrustumTest(Point3d[] points,Int32 pointIndex,Double depth,Double distance)
PickFrustumTest(PointCloud cloud,Int32 pointIndex,Double depth,Double distance)
PickMeshTopologyVertices(Mesh mesh)
Utility for picking mesh vertices
SetPickTransform(Transform transform)
UpdateClippingPlanes()
Updates the clipping plane information in pick region. The SetClippingPlanes and View fields must be called before calling UpdateClippingPlanes().
