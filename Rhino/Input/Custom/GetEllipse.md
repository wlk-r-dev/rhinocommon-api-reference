# GetEllipse

GetEllipse
GetEllipse class
Class provides user interface to define an ellipse.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetEllipse()
Constructs a GetEllispe object.

## Properties (4)

FirstPoint
Returns the first point. If in "from foci" mode, then this is the first foci point.
IsModeFromFoci
Indicates the ellipse was created from foci.
MarkFoci
Indicates the user wants the ellipse foci marked with point objects.
SecondPoint
Returns the second point. If in "from foci" mode, then this is the second foci point.

## Methods (3)

Dispose()
Actively releases the unmanaged object.
Dispose(Boolean disposing)
Releases the unmanaged object.
Get(NurbsCurve ellipse)
Prompt for the getting of an ellipse.
