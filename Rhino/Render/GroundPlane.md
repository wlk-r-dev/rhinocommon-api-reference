# GroundPlane

GroundPlane
GroundPlane class
Represents an infinite plane for implementation by renderers. See Rhino.PlugIns.RenderPlugIn.SupportsFeature .
**Inheritence: Rhino.Render.FreeFloatingBase→Rhino.Render.DocumentOrFreeFloatingBase→GroundPlane**


### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

GroundPlane()
Create a utility object not associated with any document
GroundPlane(GroundPlane g)
Create a utility object not associated with any document from another object

## Properties (11)

Altitude
Height above world XY plane in model units. Auto-altitude is computed if enabled.
AutoAltitude
Determines whether the ground plane is fixed by the Altitude property, or whether it is automatically placed at the lowest point in the model.
Enabled
Determines whether the document ground plane is enabled.
MaterialInstanceId
Id of material in material table for this ground plane.
ShadowOnly
Determines whether the ground plane shows the material assigned, or whether it is transparent, but captures shadows.
ShowUnderside
If this is off, the ground plane will not be visible when seen from below.
TextureOffset
Texture mapping offset in world units.
TextureOffsetLocked
Texture offset locked.
TextureRotation
Texture mapping rotation around world origin + offset in degrees.
TextureSize
Texture mapping single UV span size in world units.
TextureSizeLocked
Texture size locked.

## Methods (5)

BeginChange(ChangeContexts cc)
CopyFrom(FreeFloatingBase src)
CopyFrom(FreeFloatingBase src)
Copy from another object
Dispose()
EndChange()

## Events (1)

Changed
This event is raised when a GroundPlane property value is changed.
