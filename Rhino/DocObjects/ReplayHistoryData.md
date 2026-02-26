# ReplayHistoryData

ReplayHistoryData
ReplayHistoryData class
Provides history information to commands that will repeat history construction. Generally, a developer using this class will not construct a new instance, but receive one.

### Derived Classes:

Namespace: Rhino.DocObjects

## Properties (4)

Document
The document this record belongs to
HistoryVersion
ReplayHistory overrides check the version number to ensure the information saved in the history record is compatible with the current implementation of ReplayHistory
RecordId
Each history record has a unique id that Rhino assigns when it adds the history record to the history record table
Results
Provides access to BOTH inputs and outputs of the replay history operation.
Use this property to then call an appropriate UpdateToX() method and make your custom history support work.

## Methods (16)

AppendHistoryResult()
Create an empty history result and add it to the end of the Results array. Note that you should call Results again if you need them as the old Results array will be out of sync with this class.
Dispose()
GetRhinoObjRef(Int32 id)
In ReplayHistory, use GetRhinoObjRef to convert the information in a history record into the ObjRef that has up to date RhinoObject pointers
TryGetBool(Int32 id,Boolean value)
TryGetColor(Int32 id,Color value)
TryGetDouble(Int32 id,Double value)
TryGetDoubles(Int32 id,Double[] values)
TryGetGuid(Int32 id,Guid value)
TryGetGuids(Int32 id,Guid[] values)
TryGetInt(Int32 id,Int32 value)
TryGetPoint3d(Int32 id,Point3d value)
TryGetPoint3dOnObject(Int32 id,Point3d value)
TryGetString(Int32 id,String value)
TryGetTransform(Int32 id,Transform value)
TryGetVector3d(Int32 id,Vector3d value)
UpdateResultArray(IEnumerable<ReplayHistoryResult> newResults)
Update the Results array with a different set of values. Null entries in the newResults will result in empty ReplayHistoryResult elements
