# GetLine

GetLine
GetLine class
Use to interactively get a line. The Rhino "Line" command uses GetLine.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetLine()

## Properties (8)

AcceptZeroLengthLine
Controls whether or not a zero length line is acceptable. The default is to require the user to keep picking the end point until we get a point different than the start point.
FeedbackColor
If set, the feedback color is used to draw the dynamic line when the second point is begin picked. If not set, the active layer color is used.
FirstPointPrompt
Prompt when getting first point
FixedLength
If FixedLength > 0, the line must have the specified length
GetLineMode
Mode used
HaveFeedbackColor
If true, the feedback color is used to draw the dynamic line when the second point is begin picked. If false, the active layer color is used.
MidPointPrompt
Prompt when getting midpoint
SecondPointPrompt
Prompt when getting second point

## Methods (7)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
EnableAllVariations(Boolean on)
If true, then all line variations are shown if the default line mode is used
EnableFromBothSidesOption(Boolean on)
If true, then the "BothSides" option shows up when the start point is interactively picked.
EnableFromMidPointOption(Boolean on)
If true, the "MidPoint" options shows up
Get(Line line)
Perform the 'get' operation.
SetFirstPoint(Point3d point)
Use SetFirstPoint to specify the line's starting point and skip the start point interactive picking
