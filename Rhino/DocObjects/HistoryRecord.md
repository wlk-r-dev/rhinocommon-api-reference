# HistoryRecord

HistoryRecord
HistoryRecord class
Provides a single bundling of information to be passed to Rhino when setting up history for an object.
To use this object, just pass it to a RhinoDoc.Add() method along with the needed geometry. Do not reuse this class for more than one history addition.

### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (1)

HistoryRecord(Command command, int version)

## Properties (2)

CopyOnReplaceObject
When an object is replaced and the old object has a history record with this field set, the history record is copied and attached to the new object. That allows a descendant object to continue the history linkage after it is edited.
Handle
Wrapped native C++ pointer to CRhinoHistory instance

## Methods (26)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
SetBool(Int32 id,Boolean value)
SetBools(Int32 id, IEnumerable<bool> values)
SetBrep(Int32 id,Brep value)
SetColor(Int32 id,Color value)
SetColors(Int32 id, IEnumerable<Color> values)
SetCurve(Int32 id,Curve value)
SetDouble(Int32 id,Double value)
SetDoubles(Int32 id, IEnumerable<double> values)
SetGuid(Int32 id,Guid value)
SetGuids(Int32 id, IEnumerable<Guid> values)
SetHistoryVersion(Int32 historyVersion)
Specifies a non-zero integer that identifies the version of this history record. The virtual ReplayHistory() functions can check this version to avoid replaying history using information created by earlier versions of the command.
SetInt(Int32 id,Int32 value)
SetInts(Int32 id, IEnumerable<int> values)
SetMesh(Int32 id,Mesh value)
SetObjRef(Int32 id, ObjRef value)
SetPoint3d(Int32 id,Point3d value)
SetPoint3dOnObject(Int32 id, ObjRef objref,Point3d value)
SetPoint3ds(Int32 id, IEnumerable<Point3d> values)
SetString(Int32 id,String value)
SetStrings(Int32 id, IEnumerable<string> values)
SetSurface(Int32 id,Surface value)
SetTransorm(Int32 id,Transform value)
SetVector3d(Int32 id,Vector3d value)
SetVector3ds(Int32 id, IEnumerable<Vector3d> values)
