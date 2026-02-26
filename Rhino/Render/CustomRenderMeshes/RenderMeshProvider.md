# RenderMeshProvider

RenderMeshProvider
RenderMeshProvider class
A RenderMeshProvider delivers custom render primitives (in the form of RenderMeshes). Derive a public class from this with a public constructor, and this primitive provider will be added to the RDK forming a collection of providers. Each RenderMeshProvider::HasCustomRenderMeshes will be called and if it returns true, a call to RenderMeshes will be made. It is up to the provider to cache its own primitives - the IRenderMeshes::ProviderTracking class is provided for that. A provider may optionally return a collection of non-object Ids that it will provide custom render primitives for. An example of this is Grasshopper, which which will typically return a collection of the Ids of each CustomPreview component. Override this class if you are a plug-in developer intending to supply a custom set of primitives for a given object, or objectId. Examples of IRenderMeshProviders are CurvePiping, EdgeSoftening, Displacement, Shutlining, Grasshopper's CustomPreview component.

### Derived Classes:

Namespace: Rhino.Render.CustomRenderMeshes

## Constructors (1)

RenderMeshProvider()
Initializes a new instance of the RenderMeshProvider class

## Properties (3)

Name
The localized name of the provider for UI display.
NonObjectIds
A provider may optionally return a collection of non-object Ids that it will provide custom render primitives for. An example of this is Grasshopper, which which will typically return a collection of the Ids of each CustomPreview component.
ProviderId
The localized name of the provider for UI display.

## Methods (11)

Dispose()
Dispose method
Dispose(Boolean isDisposing)
Dispose method. Note that you should only ever call Dispose if you explicitly registered this RenderMeshProvider using RegisterProvider If this provider was created using automatic registration, the Dispose function will thrown an exception.
GetParameter(RhinoDoc doc,Guid objectId,String parameterName)
Runtime access to specific parameters on for a given objectId relating to this primitive provider.
HasCustomRenderMeshes(MeshType mt, ViewportInfo vp, RhinoDoc doc,Guid objectId, ref Flags flags, PlugIn plugin,DisplayPipelineAttributes attrs)
Determine if custom render primitives will be supplied for a particular object.
Progress(RhinoDoc doc,Guid[] optional_objectIds)
Provides details on the progress of custom render meshes for a document or collection of objects
ProgressForAll(RhinoDoc doc,Guid[] optional_objectIds)
Returns a complete list of progress reports for all providers for either the document or a collection of objects
RegisterProvider(RenderMeshProvider provider,PlugIn plugin)
Register RenderMeshProvider without relying on the auto-plug-in registration.
RegisterProviders(PlugIn plugin)
Register RenderMeshProviders without relying on the auto-plug-in registration
RegisterProviders(Assembly assembly,PlugIn plugin)
Register RenderMeshProviders without relying on the auto-plug-in registration
RenderMeshes(MeshType mt, ViewportInfo vp, RhinoDoc doc,Guid objectId, List<InstanceObject> ancestry, ref Flags flags, RenderMeshes previousPrimitives, PlugIn plugin,DisplayPipelineAttributes attrs)
Returns a complete set of custom render primitives for a given ObjectId.
SetParameter(RhinoDoc doc,Guid objectId,String parameterName,Object value)

## Fields (1)

m_disposed
m_disposed available for sub-classes to check.
