# FileStpWriteOptions

FileStpWriteOptions
FileStpWriteOptions class
Options used when writing a STP file

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FileStpWriteOptions()
Initializes a new instance of the FileStpWriteOptions class

## Properties (4)

Export2dCurves
Some (not most, and not Rhino) importing applications can make use of the 2-D trimming curves to get a more accurate and faster import. The size of the step file will be larger
ExportBlack
Let importing application set color for black objects. If a Rhino object has color black, no color is assigned to the object in the step file.This will cause the importing application to give the object its default color.This is desirable because black objects look like ink blots in some applications.This option is grayed out if the schema option is AP203ControConfigDesign since that schema does not include color entities.
Schema
Get and set the schema of the step file being written.
SplitClosedSurfaces
Splits closed surfaces, for example, the interior surfaces of drilled holes.

## Methods (1)

ToDictionary()
Create a dictionary of these options. This dictionary can be passed to the RhinoDoc.Export function
