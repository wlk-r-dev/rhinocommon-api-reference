# NamedParametersEventArgs

NamedParametersEventArgs
NamedParametersEventArgs class
Dictionary style class used for named callbacks from C++ -> .NET
**Inheritence: EventArgs→NamedParametersEventArgs**


### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

NamedParametersEventArgs()
Construct a new named parameter even args. You should dispose this class when you are done with it

## Methods (49)

Dispose()
Dispose native resources
Set(String name, Color value)
Set a Color value for a given key name
Set(String name,GeometryBase value)
Set geometry for a given key name
Set(String name,MeshingParameters value)
Set an MeshingParameters for the specified key
Set(String name,Point3d value)
Set a Point3d value for a given key name
Set(String name,Vector3d value)
Set a Vector3d value for a given key name
Set(String name, IEnumerable<GeometryBase> values)
Set a list of geometry for a given key name
Set(String name, IEnumerable<Guid> guidList)
Set a list of UUIDs as a value for a given key name
Set(String name, IEnumerable<ObjRef> values)
Set a list of ObjRef instances as a value for a given key name
Set(String name, IEnumerable<string> strings)
Set a list of strings as a value for a given key name
Set(String name, IEnumerable<uint> values)
Set a list of uint as a value for a given key name
Set(String name, Point value)
Set a Point value for a given key name
Set(String name,Arc value)
Set an arc for the specified key
Set(String name,Line value)
Set a line for the specified key
Set(String name,Plane plane)
Set a plane for the specified key
Set(String name,Point3d[] pts)
Set a point array for the specified key
Set(String name,Boolean value)
Set a bool value for a given key name
Set(String name,Double value)
Set a double value for a given key name
Set(String name,Guid value)
Set a Color value for a given key name
Set(String name,Int32 value)
Set an int value for a given key name
Set(String name,String value)
Set a string value for a given key name
Set(String name,UInt32 value)
Set an unsigned int for a given key name
SetWindowHandle(String name,IntPtr value)
Set a HWND on Windows or NSView* on Mac
SetWindowImageHandle(String name,IntPtr value)
Set a HWND on Windows or NSView* on Mac
TryGetArc(String name,Arc value)
Get a arc for the specified key
TryGetBool(String name,Boolean value)
Try to get a bool value for a given key name
TryGetColor(String name, out Color value)
Try to get a Color value for a given key name
TryGetDouble(String name,Double value)
Try to get a double value for a given key name
TryGetGeometry(String name,GeometryBase[] values)
TryGetGuid(String name,Guid value)
Try to get a Color value for a given key name
TryGetGuids(String name,Guid[] value)
Try to get a UUID array value for a given key name
TryGetInt(String name,Int32 value)
Try to get an int value for a given key name
TryGetLine(String name,Line value)
Get a line for the specified key
TryGetMeshParameters(String name,MeshingParameters value)
Get an MeshingParameters for the specified key
TryGetObjRefs(String name, out ObjRef[] value)
Try to get an array of ObjRef instances for a given key name
TryGetPlane(String name,Plane plane)
Get a plane for the specified key
TryGetPoint(String name,Point3d value)
Try to get a Point3d value for a given key name
TryGetPoint2i(String name, out Point value)
Try to get a Point value for a given key name
TryGetPoints(String name,Point3d[] pts)
Gets a point array for the specified key
TryGetRhinoObjects(String key,RhinoObject[] values)
Get array of RhinoObject for the specified key
TryGetString(String name,String value)
Try to get a string value for a given key name
TryGetStrings(String name,String[] value)
Try to get a string array for a given key name
TryGetUints(String name,UInt32[] value)
Try to get a uint array value for a given key name
TryGetUnmangedPointer(String name,IntPtr value)
Gets a HWND on Windows or NSVIew* on Mac
TryGetUnsignedInt(String name,UInt32 value)
Try to get an unsigned int for a given key name
TryGetVector(String name,Vector3d value)
Try to get a Vector3d value for a given key name
TryGetViewport(String name, out ViewportInfo viewport)
Try to get a viewport for a given key name
TryGetWindowHandle(String name,IntPtr value)
Gets a HWND on Windows or NSVIew* on Mac
TryGetWindowImageHandle(String name,IntPtr value)
Gets a HWND on Windows or NSVIew* on Mac
