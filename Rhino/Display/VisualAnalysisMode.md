# VisualAnalysisMode

VisualAnalysisMode
VisualAnalysisMode class
Represents a base class for visual analysis modes. This class is abstract.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (1)

VisualAnalysisMode()
Initializes a new instance of the VisualAnalysisMode class

## Properties (12)

Id
Gets the visual analysis mode GUID. The Guid is specified with the <b>System.Runtime.InteropServices.GuidAttribute</b> applied to the class.
Name
Gets the name of the analysis mode. It is used by the _What command and the object properties details window to describe the object.
RhinoCurvatureColorAnalyisModeId
Id for Rhino's built-in curvature color analysis mode. Surface curvature is shown using False color mapping.
RhinoCurvatureGraphAnalysisModeId
Id for Rhino's built-in curvature graphs analysis mode. Curvature hair is shown on curves and surfaces.
RhinoDraftAngleAnalysisModeId
Id for Rhino's built-in draft angle analysis mode. Draft angle is displayed using False colors.
RhinoEdgeAnalysisModeId
Id for Rhino's built-in edge analysis mode. Brep and mesh edges are shown in a selected color.
RhinoEdgeContinuityAlalysisModeId
Id for Rhino's built-in edge continuity analysis mode.
RhinoEmapAnalysisModeId
Id for Rhino's built-in emap analysis mode. An environment map is shown on surfaces and meshes.
RhinoThicknessAnalysisModeId
Id for Rhino's built-in thickness analysis mode.
RhinoZebraStripeAnalysisModeId
Id for Rhino's built-in zebra stripe analysis mode. Zebra stripes are shown on surfaces and meshes.
ShowIsoCurves
Gets True if this visual analysis mode will show isocuves on shaded surface objects. Often a mode's user interface will provide a way to change this setting.
The default is false.
Style
Gets the visual analysis mode style.

## Methods (16)

AdjustAnalysisMeshes(RhinoDoc doc,Guid analysisModeId)
Interactively adjusts surface analysis meshes of objects using a Rhino built-in analysis mode.
DrawBrepObject(BrepObject brep, DisplayPipeline pipeline)
Draws one brep. Override this method to add your custom behavior.
The default implementation does nothing.
DrawCurveObject(CurveObject curve, DisplayPipeline pipeline)
If Style==Wireframe, then the default decomposes the curve object into nurbs curve segments and calls the virtual DrawNurbsCurve for each segment.
DrawMesh(RhinoObject obj,Mesh mesh, DisplayPipeline pipeline)
Draws a mesh.
The default implementation does nothing.
DrawMeshObject(MeshObject mesh, DisplayPipeline pipeline)
Draws one mesh. Override this method to add your custom behavior.
The default implementation does nothing.
DrawNurbsCurve(RhinoObject obj,NurbsCurve curve, DisplayPipeline pipeline)
Draws a NURBS curve. This is a good function to override for analysis modes like curvature hair display.
The default implementation does nothing.
DrawNurbsSurface(RhinoObject obj,NurbsSurface surface, DisplayPipeline pipeline)
Draws a NURBS surface. This is a good function to override to display object-related meshes.
The default implementation does nothing.
DrawPointCloudObject(PointCloudObject pointCloud, DisplayPipeline pipeline)
Draws one point cloud. Override this method to add your custom behavior.
The default implementation does nothing.
DrawPointObject(PointObject point, DisplayPipeline pipeline)
Draws one point. Override this method to add your custom behavior.
The default implementation does nothing.
EnableUserInterface(Boolean on)
Turns the analysis mode's user interface on and off. For Rhino's built in modes this opens or closes the modeless dialog that controls the analysis mode's display settings.
Find(Guid id)
Finds a visual analysis mode by guid.
Find(Type t)
Finds a visual analysis mode by type.
ObjectSupportsAnalysisMode(RhinoObject obj)
Gets a value indicating if this visual analysis mode can be used on a given Rhino object.
Register(Type customAnalysisModeType)
Registers a custom visual analysis mode for use in Rhino. It is OK to call register multiple times for a single custom analysis mode type, since subsequent register calls will notice that the type has already been registered.
SetUpDisplayAttributes(RhinoObject obj, DisplayPipelineAttributes attributes)
If an analysis mode needs to modify display attributes, this is the place to do it. In particular, Style==Texture, then this function must be overridden.
UpdateVertexColors(RhinoObject obj,Mesh[] meshes)
If Style==falseColor, then this virtual function must be overridden. Rhino calls this function when it is time for to set the False colors on the analysis mesh vertices. For breps, there is one mesh per face. For mesh objects there is a single mesh.
