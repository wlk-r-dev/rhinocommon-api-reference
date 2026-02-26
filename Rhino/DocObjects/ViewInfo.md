# ViewInfo

ViewInfo
ViewInfo class
Represents the name and orientation of a View (and named view). views can be thought of as cameras.

### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (3)

ViewInfo()
Create a default ViewInfo instance
ViewInfo(RhinoViewport rhinoViewPort)
Access to the ViewInfo for given RhinoViewport
ViewInfo(uint docRuntimeSerialNumber)
Construct the ViewInfo for active viewport of given doc.

## Properties (13)

ClippingPlanesIds
Returns a list of clipping plane Ids associated with this view.
FocalBlurAperture
Gets or sets the Focal blur aperture of the active viewport
FocalBlurDistance
Gets or sets the Focal blur distance of the active viewport
FocalBlurJitter
Gets or sets the Focal blur jitter of the active viewport
FocalBlurMode
Gets or sets the Focal blur mode of the active viewport
FocalBlurSampleCount
Gets or sets the Focal blur sample count of the active viewport
Name
Gets or sets the name of the view.
NamedViewId
Returns a unique id if this is a named view otherwise an empty Guid.
SectionBehavior
How a view will interact with clipping planes
ShowWallpaperInGrayScale
True if wallpaper (if any) is to be shown in gray scale in this view.
Viewport
Gets the viewport, or viewing frustum, associated with this view.
WallpaperFilename
Get filename for wallpaper set to this view, if any.
WallpaperHidden
True if wallpaper (if any) is to be hidden from this view.

## Methods (3)

ClippingPlaneSurfaces()
Returns a list of ClippingPlaneSurfaces for this view.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
