# TransformObjectList

TransformObjectList
TransformObjectList class
A collection of Rhino object, grip objects, and the Rhino objects that owns the grips. Used by the TransformCommand and GetTransform classes.

### Derived Classes:

Namespace: Rhino.Collections

## Constructors (1)

TransformObjectList()

## Properties (4)

Count
Number of elements in this list
DisplayFeedbackEnabled
GripCount
Number of elements in grip list
GripOwnerCount
Number of elements in grip owner list

## Methods (11)

Add(ObjRef objref)
Add an ObjRef to this list. Use this to add polyedges so the references are properly counted
Add(RhinoObject rhinoObject)
Add a RhinoObject to this list
AddObjects(GetObject go,Boolean allowGrips)
Add objects to list with a GetObject
Clear()
Remove all elements from this list
Dispose()
Dispose(Boolean disposing)
GetBoundingBox(Boolean regularObjects,Boolean grips)
Gets the bounding box of all of the objects that this list contains.
GripArray()
Gets access to the internal GripObject array of the TransformObjectList object.
GripOwnerArray()
Gets access to the internal GripOwner array of the TransformObjectList object.
ObjectArray()
Gets access to the internal RhinoObject array of the TransformObjectList object.
UpdateDisplayFeedbackTransform(Transform xform)
