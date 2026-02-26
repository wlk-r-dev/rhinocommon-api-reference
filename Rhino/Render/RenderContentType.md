# RenderContentType

RenderContentType
RenderContentType class
Represents one of the render content types registered with Rhino.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

RenderContentType(Guid typeId)

## Properties (4)

Id
Returns the type identifier associated with this type.
InternalName
Returns the internal name identifier associated with this type.
PlugInId
RenderEngineId

## Methods (6)

Dispose()
Dispose(Boolean isDisposing)
GetAllAvailableTypes()
Gets an array of all available render content types registered with Rhino.
NewContentFromTypeId(Guid typeId, RhinoDoc doc)
NewContentFromTypeId(Guid typeId)
Create a new content specified by the Guid. This function can be used to create temporary content, as it calls ::RhRdkContentFactories().NewContentFromType().
NewRenderContent()
Returns a new instance of the render content of this type. This content can be added to a persistant list.
