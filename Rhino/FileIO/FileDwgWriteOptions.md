# FileDwgWriteOptions

FileDwgWriteOptions
FileDwgWriteOptions class
Options for writing a DWG file

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FileDwgWriteOptions()
Initializes a new instance of the FileDwgWriteOptions class

## Properties (27)

ColorMethod
pallette index: clrACI, RGB: clrRGB
CurveChordHeight
Absolute distance from pline to nurb
CurveMaxAngleDegrees
Angle between pline segments in writing curve
CurveMaxAngleRadians
Angle between pline segments in writing curve
CurveSegmentLength
Max length for any polyline segment
CurveUseChordHeight
CurveUseMaxAngle
CurveUseSegmentLength
ExportArcsAs
ExportLinesAs
ExportMeshesAs
Rhino meshes as polyface meshes or 3dfaces
ExportPolycurvesAs
ExportPolylinesAs
ExportSplinesAs
ExportSurfacesAs
Rhino surcaces as meshes(0) or curves(1) or acis(2)
Flatten
Project to cplane or view
FullLayerPath
write layernames as Parent$Child or Child
IsDefault
MinPointDistance
NoDxfHeader
write an entities only dxf file ( R12 only)
PreserveArcNormals
Users wanted to use Pedit in AutoCAD to join them into plines and that didn't work if the normals of arcs being joined are different. Default will be True and will change the behavior
Simplify
use lines and arcs where possible
SimplifyTolerance
SplitPolycurves
Explode polycurves before exporting
SplitSplines
Split splines at FMKs before exporting
UseLWPolylines
Version
Version of DWG file to write

## Methods (1)

ToDictionary()
Create a dictionary of these options. This dictionary can be passed to the RhinoDoc.Export function
