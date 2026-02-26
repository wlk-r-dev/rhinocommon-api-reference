# File3dmShutLining

File3dmShutLining
File3dmShutLining class
Represents the shut-lining attached to file3dm object attributes.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (4)

AutoUpdate
Specifies whether the shut-lining automatically updates or not.
Faceted
Specifies whether the shut-lining is faceted or not.
ForceUpdate
Specifies whether updating is forced or not.
On
Specifies whether shut-lining is enabled or not.

## Methods (13)

AddCurve()
Adds a new curve to the shut-lining. The curve will have an id of Guid.Empty. After adding a curve, you should set the id to that of a curve in the model that will be used to calculate the shut-lining.
CurveEnabled(Guid curve_id)
Return whether shut-line is created for the given curve.
CurveIsBump(Guid curve_id)
Returns whether to create a bump instead of a dent for the given curve.
CurveProfile(Guid curve_id)
Returns the profile of the shut-line for the given curve.
CurvePull(Guid curve_id)
Returns whether the given curve is pulled to the surface before creating the shut-line.
CurveRadius(Guid curve_id)
Returns the radius of the pipe used to create the shut-line for the given curve.
DeleteAllCurves()
Deletes all the curves from the shut-lining.
GetCurves()
Gets all the curves on the shut-lining. Each curve is identified by a Guid. If there are no curves present, the array will be empty.
SetCurveEnabled(Guid curve_id,Boolean enabled)
Sets whether shut-line is created for the given curve.
SetCurveIsBump(Guid curve_id,Boolean b)
Sets whether to create a bump instead of a dent for the given curve.
SetCurveProfile(Guid curve_id,Int32 profile)
Sets the profile of the shut-line for the given curve.
SetCurvePull(Guid curve_id,Boolean pull)
Sets whether the given curve is pulled to the surface before creating the shut-line.
SetCurveRadius(Guid curve_id,Double radius)
Sets the radius of the pipe used to create the shut-line for the given curve.
