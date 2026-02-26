# CustomRenderMeshProvider

CustomRenderMeshProvider
CustomRenderMeshProvider class
You must call CustomRenderMeshProvider.RegisterProviders() from your plug-ins OnLoad override for each assembly containing a custom mesh provider. Only publicly exported classes derived from CustomRenderMeshProvider with a public constructor that has no parameters will get registered.
Derived Classes: CustomRenderMeshProvider2
Namespace: Rhino.Render

## Constructors (1)

CustomRenderMeshProvider()
Default constructor

## Properties (6)

CurvePipingId
DisplacementId
EdgeSofteningId
Name
The name of the provider for UI display.
ShutLiningId
ThickeningId

## Methods (9)

AllObjectsChanged()
Call this method if your render meshes change.
AllObjectsChanged(RhinoDoc doc)
Call this method if your render meshes change.
BoundingBox(ViewportInfo vp, RhinoObject obj, RhinoDoc doc,Guid requestingPlugIn,DisplayPipelineAttributes attrs)
BoundingBox(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
Returns a bounding box for the custom render meshes for the given object.
BuildCustomMeshes(ViewportInfo vp, RenderPrimitiveList objMeshes,Guid requestingPlugIn,Boolean meshType)
Build custom render mesh(es).
DocumentBasedMeshesChanged(RhinoDoc doc)
ObjectChanged(RhinoDoc doc, RhinoObject obj)
RegisterProviders(Assembly assembly,Guid pluginId)
Call this method once from your plug-ins OnLoad override for each assembly containing a custom mesh provider. Only publicly exported classes derived from CustomRenderMeshProvider with a public constructor that has no parameters will get registered.
WillBuildCustomMeshes(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
Determines if custom render meshes will be built for a particular object.
