# SilhouetteType

SilhouetteType
SilhouetteType enum
Enumerates the different types of silhouettes and their origins.

### Derived Classes:

Namespace: Rhino.Geometry
Available since: 6.0
Values (12)
None = UnsafeNativeMethods.SilEventType.None
None.
Projecting = UnsafeNativeMethods.SilEventType.Projecting
Boundary of a region that projects to a curve. The view direction is tangent to the surface over the entire region.
TangentProjects = UnsafeNativeMethods.SilEventType.TanProjects
Tangent silhouette curve where the curve projects to a point (within tolerance). In this case side_fill[i] is meaningless so it's left unset.
Tangent = UnsafeNativeMethods.SilEventType.Tangent
Tangent silhouette curve. The view direction is tangent to the surface along the curve.
Crease = UnsafeNativeMethods.SilEventType.Crease
Crease on geometry that is a silhouette.
Boundary = UnsafeNativeMethods.SilEventType.Boundary
Boundary of geometry is always a silhouette.
NonSilhouetteCrease = UnsafeNativeMethods.SilEventType.NonSilCrease
A non-silhouette crease, meaning both sides are visible.
NonSilhouetteTangent = UnsafeNativeMethods.SilEventType.NonSilTangent
A non-silhouette tangent edge that is not a crease.
NonSilhouetteSeam = UnsafeNativeMethods.SilEventType.NonSilSeam
A non-silhouette surface seam.
SectionCut = UnsafeNativeMethods.SilEventType.SectionCut
Intersection with a clipping plane.
MiscellaneousFeature = UnsafeNativeMethods.SilEventType.MiscFeature
Miscellaneous curve feature.
DraftCurve = UnsafeNativeMethods.SilEventType.DraftCurve
Draft curve is a curve of constant draft angle.
