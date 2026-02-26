# RhinoView

RhinoView
RhinoView class
A RhinoView represents a single "window" display of a document. A view could contain one or many RhinoViewports (many in the case of Layout views with detail viewports). Standard Rhino modeling views have one viewport.
Derived Classes: RhinoPageView
Namespace: Rhino.Display

## Properties (17)

ActiveViewport
The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.
ActiveViewportID
Returns viewport ID for the active viewport. Faster than ActiveViewport function when working with page views.
Bounds
Gets the size and location of the view including its non-client elements, in pixels, relative to the parent control.
ClientRectangle
Gets the rectangle that represents the client area of the view.
DisplayPipeline
Gets the display pipeline used for this view.
Document
EnableDrawing
Gets or sets the 'drawing enabled' flag. By default, drawing is enabled.
There are some rare situations where scripts want to disable drawing for a while.
Floating
Floating state of RhinoView. if true, then the view will be in a floating frame window. Otherwise the view will be embedded in the main frame.
Handle
Gets the window handle that this view is bound to.
InDynamicViewChange
True if the view is being dynamically changed by mouse moves, arrow keys, trackballs, etc.
MainViewport
A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.
Maximized
RealtimeDisplayMode
Gets the RealtimeDisplayMode active for this view. None if the view doesn't have a RealtimeDisplayMode set.
RuntimeSerialNumber
ScreenRectangle
Gets the rectangle that represents the client area of the view in screen coordinates.
Size
Gets or sets the size of the view
TitleVisible
Visibility of the viewport title window.

## Methods (24)

CaptureToBitmap()
Capture View contents to a bitmap.
CaptureToBitmap(DisplayModeDescription mode)
Capture View contents to a bitmap using a display mode description to define how drawing is performed.
CaptureToBitmap(DisplayPipelineAttributes attributes)
Captures view contents to a bitmap using display attributes to define how drawing is performed.
CaptureToBitmap(Boolean grid,Boolean worldAxes,Boolean cplaneAxes)
Captures the view contents to a bitmap allowing for visibility of grid and axes.
CaptureToBitmap(Size size, DisplayModeDescription mode)
Capture View contents to a bitmap using a display mode description to define how drawing is performed.
CaptureToBitmap(Size size, DisplayPipelineAttributes attributes)
Capture View contents to a bitmap using display attributes to define how drawing is performed.
CaptureToBitmap(Size size,Boolean grid,Boolean worldAxes,Boolean cplaneAxes)
Captures a part of the view contents to a bitmap allowing for visibility of grid and axes.
CaptureToBitmap(Size size)
Capture View contents to a bitmap.
ClientToScreen(Point2d clientPoint)
ClientToScreen(Point clientPoint)
Close()
Remove this View from Rhino. DO NOT attempt to use this instance of this class after calling Close.
CreateShadedPreviewImage(String imagePath,Size size,Boolean ignoreHighlights,Boolean drawConstructionPlane,Boolean useGhostedShading)
Creates a bitmap preview image of model.
CreateWireframePreviewImage(String imagePath,Size size,Boolean ignoreHighlights,Boolean drawConstructionPlane)
Creates a bitmap preview image of model.
Equals(Object obj)
FromRuntimeSerialNumber(UInt32 serialNumber)
Get a RhinoView from it's unique runtime serial number
GetHashCode()
MouseCaptured(Boolean bIncludeMovement)
Returns whether or not the mouse is captured in this view.
Redraw()
Redraws this view.
ScreenToClient(Point2d screenPoint)
ScreenToClient(Point screenPoint)
Converts a point in screen coordinates to client coordinates for this view.
ShowToast(String message,Int32 textHeight,PointF location)
Shows a temporary popup message in the lower right corner of the view
ShowToast(String message,Int32 textHeight)
Shows a temporary popup message in the lower right corner of the view
ShowToast(String message)
Shows a temporary popup message in the lower right corner of the view
SpeedTest(Int32 frameCount,Boolean freezeDrawList,Int32 direction,Double angleDeltaRadians)

## Events (6)

Create
Destroy
EnableDrawingChanged
Called when the state of <b>EnableDrawing</b> changes.
Modified
Rename
SetActive
