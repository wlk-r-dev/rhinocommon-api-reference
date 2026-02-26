# RhinoReplaceObjectEventArgs

RhinoReplaceObjectEventArgs
RhinoReplaceObjectEventArgs class
RhinoDoc.ReplaceRhinoObject event arguments.
**Inheritence: EventArgs→RhinoReplaceObjectEventArgs**


### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0

## Properties (4)

Document
The document where the event occurred.
NewRhinoObject
The new replacement object, or the object about to be added. At the time <b>RhinoDoc.ReplaceRhinoObject</b> is called, this object has not been added to the document. Thus, this object's id will be <b>Guid.Empty</b> .
ObjectId
The id of the existing object, or the object about to be deleted. At the time <b>RhinoDoc.ReplaceRhinoObject</b> is called, this object has not been deleted.
OldRhinoObject
The existing object, or the object about to be deleted. At the time <b>RhinoDoc.ReplaceRhinoObject</b> is called, this object has not been deleted.
