# CustomRenderMeshProvider2

CustomRenderMeshProvider2
CustomRenderMeshProvider2 class
**Inheritence: Rhino.Render.CustomRenderMeshProvider→CustomRenderMeshProvider2**


### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

CustomRenderMeshProvider()
Default constructor
CustomRenderMeshProvider2()
Initializes a new instance of the CustomRenderMeshProvider2 class

## Properties (6)

CurvePipingId
DisplacementId
EdgeSofteningId
Name
The name of the provider for UI display.
ShutLiningId
ThickeningId

## Methods (15)

AllObjectsChanged()
Call this method if your render meshes change.
AllObjectsChanged(RhinoDoc doc)
Call this method if your render meshes change.
BoundingBox(ViewportInfo vp, RhinoObject obj, RhinoDoc doc,Guid requestingPlugIn,DisplayPipelineAttributes attrs)
BoundingBox(ViewportInfo vp, RhinoObject obj, RhinoDoc doc,Guid requestingPlugIn,DisplayPipelineAttributes attrs)
BoundingBox(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
BoundingBox(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
Returns a bounding box for the custom render meshes for the given object.
BuildCustomMeshes(ViewportInfo vp, RenderPrimitiveList objMeshes,Guid requestingPlugIn,Boolean meshType)
Build custom render mesh(es).
BuildCustomMeshes(ViewportInfo vp, RenderPrimitiveList objMeshes,Guid requestingPlugIn,Boolean preview)
BuildCustomMeshes(ViewportInfo vp, RhinoDoc doc, RenderPrimitiveList objMeshes,Guid requestingPlugIn,DisplayPipelineAttributes attrs)
DocumentBasedMeshesChanged(RhinoDoc doc)
ObjectChanged(RhinoDoc doc, RhinoObject obj)
RegisterProviders(Assembly assembly,Guid pluginId)
Call this method once from your plug-ins OnLoad override for each assembly containing a custom mesh provider. Only publicly exported classes derived from CustomRenderMeshProvider with a public constructor that has no parameters will get registered.
WillBuildCustomMeshes(ViewportInfo vp, RhinoObject obj, RhinoDoc doc,Guid requestingPlugIn,DisplayPipelineAttributes attrs)
WillBuildCustomMeshes(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
WillBuildCustomMeshes(ViewportInfo vp, RhinoObject obj,Guid requestingPlugIn,Boolean preview)
Determines if custom render meshes will be built for a particular object.
