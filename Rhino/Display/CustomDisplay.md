# CustomDisplay

CustomDisplay
CustomDisplay class
Provides some basic (indeed, very basic) mechanisms for drawing custom geometry in viewports.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (1)

CustomDisplay(bool enable)
Constructs a new CustomDisplay instance. Youmustcall Dispose() when you are done with this instance, otherwise the display methods will never be switched off.

## Properties (3)

ClippingBox
Gets the clipping box of this CustomDisplay.
Enabled
Gets or sets the Enabled state of this CustomDisplay instance. If you wish to terminate this CustomDisplay, place a call to Dispose() instead.
IsDisposed
Gets a value indicating whether this CustomDisplay instance has been disposed. Once a CustomDisplay has been disposed, you can no longer use it.

## Methods (27)

AddArc(Arc arc, Color color,Int32 thickness)
Adds a new, colored arc to the display list.
AddArc(Arc arc, Color color)
Adds a new, colored arc to the display list.
AddArc(Arc arc)
Adds a new, black arc to the display list.
AddCircle(Circle circle, Color color,Int32 thickness)
Adds a new, colored circle to the display list.
AddCircle(Circle circle, Color color)
Adds a new, colored arc to the display list.
AddCircle(Circle circle)
Adds a new, black circle to the display list.
AddCurve(Curve curve, Color color,Int32 thickness)
Adds a new, colored curve to the display list. The curve will be duplicated so changes to the original will not affect the display.
AddCurve(Curve curve, Color color)
Adds a new, colored curve to the display list. The curve will be duplicated so changes to the original will not affect the display.
AddCurve(Curve curve)
Adds a new, black curve to the display list. The curve will be duplicated so changes to the original will not affect the display.
AddLine(Line line, Color color,Int32 thickness)
Adds a new, colored line to the display list.
AddLine(Line line, Color color)
Adds a new, colored line to the display list.
AddLine(Line line)
Adds a new, black line to the display list.
AddPoint(Point3d point, Color color, PointStyle style,Int32 radius)
Adds a new stylized point to the display list.
AddPoint(Point3d point, Color color)
Adds a new colored point to the display list.
AddPoint(Point3d point)
Adds a new, black point to the display list.
AddPoints(IEnumerable<Point3d> points, Color color, PointStyle style,Int32 radius)
Adds a collection of stylized points to the display list.
AddPoints(IEnumerable<Point3d> points, Color color)
Adds a collection of colored points to the display list.
AddPoints(IEnumerable<Point3d> points)
Adds a collection of black points to the display list.
AddPolygon(IEnumerable<Point3d> polygon, Color fillColor, Color edgeColor,Boolean drawFill,Boolean drawEdge)
Adds a polygon to the drawing list. Polygons are not like Hatches, when you supply a concave polygon, the shading probably won't work.
AddText(String text, Plane plane,Double size, Color color)
Adds a new, colored 3D text object to the display list.
AddText(String text, Plane plane,Double size)
Adds a new, black 3D text object to the display list.
AddText(Text3d text, Color color)
Adds a new 3D text object to the display list.
AddVector(Point3d anchor, Vector3d span, Color color,Boolean drawAnchor)
Adds a new, colored vector to the display list.
AddVector(Point3d anchor, Vector3d span, Color color)
Adds a new, colored vector to the display list.
AddVector(Point3d anchor, Vector3d span)
Adds a new, black vector to the display list.
Clear()
Clear the drawing lists.
Dispose()
Dispose this CustomDisplay instance. You must call this function in order to properly shut down the CustomDisplay.
