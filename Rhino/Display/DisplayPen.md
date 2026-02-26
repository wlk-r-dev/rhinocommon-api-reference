# DisplayPen

DisplayPen
DisplayPen class
Pen used to define stroke applied to several DisplayPipeline draw functions

### Derived Classes:

Namespace: Rhino.Display

## Constructors (1)

DisplayPen()
Initializes a new instance of the DisplayPen class

## Properties (10)

CapStyle
How caps are drawn at the ends of open curves
Color
Color applied to stroke
HaloColor
Halos are blended colors drawn around a curve for purposes like selection
HaloThickness
Halos are blended colors drawn around a curve for purposes like selection
JoinStyle
How corners of curves are joined
PatternBySegment
Restart patterns at corners in a curve
PatternLengthInWorldUnits
If true, lengths in pattern definition are interpreted to be in world units. If false, screen pixel distances are used.
PatternOffset
Offset to apply to pattern. If RhinoMath.UnsetSingle, then pattern is centered to keep even dash lengths at ends
Thickness
Thickness for stroke
ThicknessSpace
Coordinate system for the pen's thickness

## Methods (6)

Duplicate()
Create a duplicate of this display pen.
FromLinetype(Linetype linetype,Color color,Double patternScale)
Create a display pen that matches a linetype definition
PatternAsArray()
Get the pattern for this pen as an array of dash,gap,dash,gap... values
SetPattern(IEnumerable<float> dashesAndGaps)
Set pattern to apply for a stroke.
SetTaper(Single startThickness,Single endThickness, Point2f taperPoint)
Positions and thickness at those positions along a curve that define a taper.
TaperAsArray()
Collection of positions and thicknesses at those positions to define a taper Rhino currently only supports either no taper or a single taper. An array is used here in case Rhino supports multiple taper values in the future.
