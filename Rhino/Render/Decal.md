# Decal

Decal
Decal class
Represents a decal, or a picture that can be moved on an object.

### Derived Classes:

Namespace: Rhino.Render

## Properties (18)

CRC
The decal CRC identifies a decal by its state. Multiple decals which would be exactly the same would have the same CRC and are culled from the system. If you store this value with the intention of using it to find the decal again later, you must update your stored value whenever the decal state changes. You can detect when a decal changes by watching for the OnUserDataTransformed event.
DecalMapping
Gets the decal's mapping.
DecalProjection
Gets the decal's projection. Used only when mapping is planar.
EndLatitude
Gets the end angle of the decal's arc of latitude or 'horizontal sweep'. This is actually a LONGITUDINAL angle. Only used when mapping is cylindrical or spherical. This is deprecated in favor of HorzSweep().
EndLongitude
Gets the end angle of the decal's arc of longitude or 'vertical sweep'. This is actually a LATITUDINAL angle. Only used when mapping is spherical. This is deprecated in favor of VertSweep().
Height
Gets the height of the decal. Only used when mapping is cylindrical.
IsVisible
Gets the decal's visibility.
Mapping
Gets the decal's mapping.
MapToInside
Used only when mapping is cylindrical or spherical.
Origin
Gets the origin of the decal in world space.
Projection
Gets the decal's projection. Used only when mapping is planar.
Radius
Gets the radius of the decal. Only used when mapping is cylindrical or spherical.
StartLatitude
Gets the start angle of the decal's arc of latitude or 'horizontal sweep'. This is actually a LONGITUDINAL angle. Only used when mapping is cylindrical or spherical. This is deprecated in favor of HorzSweep().
StartLongitude
Gets the start angle of the decal's arc of longitude or 'vertical sweep'. This is actually a LATITUDINAL angle. Only used when mapping is spherical. This is deprecated in favor of VertSweep().
TextureInstanceId
Gets the texture ID for this decal.
Transparency
Gets the decal's transparency in the range 0 to 1.
VectorAcross
Gets the vector across. For cylindrical and spherical mapping, the vector is unitized.
VectorUp
For cylindrical and spherical mapping, the vector is unitized.

## Methods (17)

ConstPointer()
Create(DecalCreateParams createParams)
CustomData()
Gets decal custom data for the current renderer. See Rhino.Plugins.RenderPlugIn.ShowDecalProperties.
CustomData(Guid renderer)
Gets decal custom data for a specified renderer. See Rhino.Plugins.RenderPlugIn.ShowDecalProperties.
Dispose()
Dispose(Boolean isDisposing)
GetTextureMapping()
The TextureMapping of the decal.
GetUVBounds(Double min_u,Double min_v,Double max_u,Double max_v)
The UV bounds of the decal. Only used when mapping is UV.
HorzSweep(Double sta,Double end)
Gets the angles of the decal's arc of 'horizontal sweep'. Replaces StartLatitude and EndLatitude.
NonConstPointer()
TextureRenderCRC(TextureRenderHashFlags rh, LinearWorkflow lw)
This method is deprecated in favor of TextureRenderHash below.
TextureRenderCRC(TextureRenderHashFlags rh)
This method is deprecated in favor of TextureRenderHash below.
TextureRenderHash(CrcRenderHashFlags flags, LinearWorkflow lw)
Get the texture render hash for the referenced texture using the specified CrcRenderHashFlags and linear workflow.
TextureRenderHash(CrcRenderHashFlags flags)
Get the texture render hash for the referenced texture using the specified CrcRenderHashFlags.
TryGetColor(Point3d point,Vector3d normal,Color4f colInOut,Point2d uvOut)
Blend a color with the decal color at a given point. Please note that this function is very slow so you should only use it if you're not overly concerned about performance. Also please note that this function is actually a 'blend' operation, not a True 'get' operation and is sensitive to the value passed into the colInOut parameter. The alpha value of colInOut is used as the blend amount where 0 means 'all decal RGB' and 1 means 'all colInOut RGB'. If you want to simply GET the decal color, you must pass 0 for colInOut alpha.
UVBounds(Double minUOut,Double minVOut,Double maxUOut,Double maxVOut)
The UV bounds of the decal. Only used when mapping is UV.
VertSweep(Double sta,Double end)
Gets the angles of the decal's arc of 'vertical sweep'. Replaces StartLongitude and EndLongitude.
