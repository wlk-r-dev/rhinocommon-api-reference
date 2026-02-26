# HatchLine

HatchLine
HatchLine class
Hatch lines are used by hatch pattern to specify the dashes and offset patterns of the lines.
Each line has the following information: Angle is the direction of the line counter-clockwise from the x-axis. The first line origin is at the base point. Each line repetition is offset from the previous line. Offset.X is parallel to the line and Offset.Y is perpendicular to the line. The base and offset values are rotated by the line's angle to produce a location in the hatch pattern's coordinate system. There can be gaps and dashes specified for drawing the line. If there are no dashes, the line is solid. Negative length dashes are gaps. Positive length dashes are drawn as line segments.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 8.0

## Constructors (2)

HatchLine()
Construts a new hatch line.
HatchLine(HatchLine hatchLine)
Construts a new hatch line.

## Properties (7)

Angle
Gets and sets the angle, in radians, of the hatch line. The angle is measured counter-clockwise from the x-axis.
BasePoint
Get and sets this line's 2d base point.
DashCount
Gets the number of dashes + gaps in this line.
GetDashes
Gets all of the dashes.
IsValid
Verifies a hatch line is valid.
Offset
Get and sets this line's 2d offset for line repetitions. Offset.X is shift parallel to line. Offset.Y is spacing perpendicular to line.
PatternLength
Get the total length of a pattern repeat.

## Methods (5)

AppendDash(Double dash)
Add a dash to the pattern.
DashAt(Int32 dashIndex)
Get the dash length at the specified index.
Dispose()
Actively releases the unmanaged object.
Dispose(Boolean disposing)
Releases the unmanaged object.
SetDashes(IEnumerable<double> dashes)
Sets a new dash array.
