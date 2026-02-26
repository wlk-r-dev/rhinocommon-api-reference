# RenderMeshes

RenderMeshes
RenderMeshes class
RenderMeshes is a collection of geometry instances for a given ObjectId typically returned by the Custom Render primitive system. As each set of primitives is returned by the RenderMeshProviders in turn, the running hash is updated with new information about the primitive modifications that have been made along the way.

### Derived Classes:

Namespace: Rhino.Render.CustomRenderMeshes

## Constructors (2)

RenderMeshes(RhinoDoc doc, Guid objectId, Guid renderMeshProviderId, uint runningHash, uint flags)
Create a new render primitives collection.
RenderMeshes(RhinoDoc doc, Guid objectId, Guid renderMeshProviderId, uint runningHash)
Create a new render primitives collection.

## Properties (4)

Document
The document with which this IRenderMeshes object is associated.
Hash
The running hash for these render meshes.
InstanceCount
The number of instance objects in this collection.
ObjectId
The ObjectId with which this IRenderMeshes object is associated.

## Methods (5)

AddInstance(Instance instance)
Adds a new instance to the render primitives collection.
Dispose()
Dispose this collection
Dispose(Boolean isDisposing)
Dispose
GetEnumerator()
Return an object to iterator over the instances in the collection
GetHashCode()
Overrides default hash code function - just returns Hash
