# GripsDrawEventArgs

GripsDrawEventArgs
GripsDrawEventArgs class
**Inheritence: EventArgs→Rhino.Display.DrawEventArgs→GripsDrawEventArgs**


### Derived Classes:

Namespace: Rhino.DocObjects.Custom

## Properties (10)

ControlPolygonStyle
What kind of line is used to display things like control polygons. 0 = no control polygon, 1 = solid control polygon, 2 = dotted control polygon.
Display
DrawDynamicStuff
If true, then draw stuff that does not move when grips are dragged, like the control polygon of the "original" curve.
DrawStaticStuff
If true, then draw stuff that moves when grips are dragged, like the curve being bent by a dragged control point.
GripColor
GripStatusCount
LockedGripColor
RhinoDoc
SelectedGripColor
Viewport

## Methods (5)

DrawControlPolygonLine(Line line, GripStatus startStatus, GripStatus endStatus)
Draws the lines in a control polygons.
This is an helper function.
DrawControlPolygonLine(Line line,Int32 startStatus,Int32 endStatus)
Draws the lines in a control polygons.
This is an helper function.
DrawControlPolygonLine(Point3d start,Point3d end,Int32 startStatus,Int32 endStatus)
Draws the lines in a control polygons.
This is an helper function.
GripStatus(Int32 index)
RestoreViewportSettings()
