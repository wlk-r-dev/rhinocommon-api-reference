# RhinoGet

RhinoGet
RhinoGet class
Base class for GetObject, GetPoint, GetSphere, etc. You will never directly create a RhinoGet but you will use its member functions after calling GetObject::GetObjects(), GetPoint::GetPoint(), and so on. Provides tools to set command prompt, set command options, and specify if the "get" can optionally accept numbers, nothing (pressing enter), and undo.

### Derived Classes:

Namespace: Rhino.Input

## Constructors (1)

RhinoGet()
Initializes a new instance of the RhinoGet class

## Properties (1)

AllBitmapFileTypes

## Methods (48)

Get2dRectangle(Boolean solidPen, out Rectangle rectangle, out RhinoView rectView)
Gets a rectangle in view window coordinates.
GetAngle(String commandPrompt, Point3d basePoint, Point3d referencePoint,Double defaultAngleRadians,Double angleRadians)
Allows user to interactively pick an angle
GetArc(out Arc arc)
GetBool(String prompt,Boolean acceptNothing,String offPrompt,String onPrompt,Boolean boolValue)
Easy to use Boolean getter.
GetBox(out Box box, GetBoxMode mode, Point3d basePoint,String prompt1,String prompt2,String prompt3)
Asks the user to select a Box in the viewport.
GetBox(out Box box)
Asks the user to select a Box in the viewport.
GetBoxWithCounts(Int32 xMin,Int32 xCount,Int32 yMin,Int32 yCount,Int32 zMin,Int32 zCount, out Point3d[] corners)
Gets a 3d box with prompts for counts in X, Y and Z directions.
GetCircle(out Circle circle)
GetColor(String prompt,Boolean acceptNothing, ref Color color)
Easy to use color getter.
GetFileName(GetFileNameMode mode,String defaultName,String title,Object parent, BitmapFileTypes fileTypes)
GetFileName(GetFileNameMode mode,String defaultName,String title,Object parent)
GetFileNameScripted(GetFileNameMode mode,String defaultName)
GetGrip(out GripObject grip,String prompt)
GetGrips(out GripObject[] grips,String prompt)
GetHelix(out NurbsCurve helix)
GetInteger(String prompt,Boolean acceptNothing,Int32 outputNumber,Int32 lowerLimit,Int32 upperLimit)
Easy to use number getter.
GetInteger(String prompt,Boolean acceptNothing,Int32 outputNumber)
Easy to use number getter.
GetLine(out Line line)
GetLinearDimension(out LinearDimension dimension)
GetMeshParameters(RhinoDoc doc, ref MeshingParameters parameters,Int32 uiStyle)
Asks the user to specify meshing parameters.
GetMultipleObjects(String prompt,Boolean acceptNothing, GetObjectGeometryFilter filter, out ObjRef[] rhObjects)
Easy to use object getter for getting multiple objects.
GetMultipleObjects(String prompt,Boolean acceptNothing, ObjectType filter, out ObjRef[] rhObjects)
Easy to use object getter for getting multiple objects.
GetNumber(String prompt,Boolean acceptNothing,Double outputNumber,Double lowerLimit,Double upperLimit)
Easy to use number getter.
GetNumber(String prompt,Boolean acceptNothing,Double outputNumber)
Easy to use number getter.
GetOneObject(String prompt,Boolean acceptNothing, GetObjectGeometryFilter filter, out ObjRef objref)
Easy to use object getter.
GetOneObject(String prompt,Boolean acceptNothing, ObjectType filter, out ObjRef rhObject)
Easy to use object getter.
GetPlane(out Plane plane)
Gets an oriented infinite plane.
GetPoint(String prompt,Boolean acceptNothing, out Point3d point)
Gets a point coordinate from the document.
GetPointOnMesh(MeshObject meshObject,String prompt,Boolean acceptNothing, out Point3d point)
Gets a point constrained to an existing mesh in the document.
GetPointOnMesh(RhinoDoc doc, MeshObject meshObject,String prompt,Boolean acceptNothing, out Point3d point)
Gets a point constrained to an existing mesh in the document.
GetPointOnMesh(RhinoDoc doc,Guid meshObjectId,String prompt,Boolean acceptNothing, out Point3d point)
Gets a point constrained to an existing mesh in the document.
GetPointOnMesh(Guid meshObjectId,String prompt,Boolean acceptNothing, out Point3d point)
Gets a point constrained to an existing mesh in the document.
GetPolygon(Int32 numberSides,Boolean inscribed, out Polyline polyline)
GetPolygon(Boolean useActiveLayerLinetype,Int32 numberSides,Boolean inscribed, out Polyline polyline)
GetPolyline(out Polyline polyline)
GetPrintWindow(ref ViewCaptureSettings settings)
GetRectangle(GetBoxMode mode, Point3d firstPoint, IEnumerable<string> prompts, out Point3d[] corners)
Gets a 3d rectangle made up of four points.
GetRectangle(out Point3d[] corners)
Gets a 3d rectangle.
GetRectangle(String firstPrompt, out Point3d[] corners)
Gets a 3d rectangle.
GetRectangleWithCounts(Int32 xMin,Int32 xCount,Int32 yMin,Int32 yCount, out Point3d[] corners)
Gets a 3d rectangle with prompts for counts in X and Y directions.
GetSpiral(out NurbsCurve spiral)
GetString(String prompt,Boolean acceptNothing,String outputString)
Easy to use string getter.
GetView(String commandPrompt, out RhinoView view)
Allows the user to interactively pick a viewport.
InGet(RhinoDoc doc)
Returns True if the document is current in a "Get" operation.
InGetObject(RhinoDoc doc)
Returns True if currently in a GetObject.GetObjects()
InGetPoint(RhinoDoc doc)
Returns True if currently in a GetPoint.Get()
StringToCommandOptionName(String englishString,String localizedString)
Convert some arbitrary string value to a valid command option name removing any invalid characters.
StringToCommandOptionName(String stringToConvert)
Convert some arbitrary string value to a valid command option name removing any invalid characters.
