# TextureMappingType

TextureMappingType
TextureMappingType enum
Defines enumerated constants for mapping types such as planar, cylindrical or spherical.

### Derived Classes:

Namespace: Rhino.Render
Available since: 5.0
Values (11)
None = UnsafeNativeMethods.TextureMappingType.NoMapping
No mapping is selected.
SurfaceParameters = UnsafeNativeMethods.TextureMappingType.SrfpMapping
(u, v) = linear transform of surface params, w = 0.
PlaneMapping = UnsafeNativeMethods.TextureMappingType.PlaneMapping
(u, v, w) = 3d coordinates wrt frame.
CylinderMapping = UnsafeNativeMethods.TextureMappingType.CylinderMapping
(u, v, w) = longitude, height, radius.
SphereMapping = UnsafeNativeMethods.TextureMappingType.SphereMapping
(u, v, w) = longitude,latitude,radius.
BoxMapping = UnsafeNativeMethods.TextureMappingType.BoxMapping
Box mapping type.
MeshMappingPrimitive = UnsafeNativeMethods.TextureMappingType.MeshMappingPrimitive
Mapping primitive is a mesh.
SurfaceMappingPrimitive = UnsafeNativeMethods.TextureMappingType.SrfMappingPrimitive
Mapping primitive is a surface.
BrepMappingPrimitive = UnsafeNativeMethods.TextureMappingType.BrepMappingPrimitive
Mapping primitive is a brep.
OcsMapping = UnsafeNativeMethods.TextureMappingType.OcsMapping
OCS mapping type (WCS/WCS Box with object frame).
FalseColors = UnsafeNativeMethods.TextureMappingType.FalseColors
Some sort of False color mapping used to set per vertex colors
