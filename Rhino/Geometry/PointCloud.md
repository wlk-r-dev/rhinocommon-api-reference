# PointCloud

PointCloud
PointCloud class
Represents a collection of coordinates with optional normal vectors and colors.
**Inheritence: Rhino.Runtime.CommonObject→Rhino.Geometry.GeometryBase→PointCloud**


### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (7)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
GeometryBase(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
PointCloud()
Initializes a new instance of the <b>PointCloud</b> class that is empty.
PointCloud(IEnumerable<Point3d> points)
Initializes a new instance of the <b>PointCloud</b> class, copying the content from a set of points.
PointCloud(PointCloud other)
Initializes a new instance of the <b>PointCloud</b> class, copying (Merge) the content of another point cloud.
PointCloud(SerializationInfo info, StreamingContext context)
Binds with the Rhino default serializer to support object persistence.

## Properties (20)

ContainsColors
Gets a value indicating whether or not the points in this point cloud have colors assigned to them.
ContainsHiddenFlags
Gets a value indicating whether or not the points in this point cloud have hidden flags assigned to them.
ContainsNormals
Gets a value indicating whether or not the points in this point cloud have normals assigned to them.
ContainsPointValues
Gets a value indicating whether or not the points in this point cloud have extra values assigned to them. Extra values can be used to store a user-defined values, such as intensity.
Count
Gets the number of points in this point cloud.
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
HasBrepForm
Returns True if the Brep.TryConvertBrep function will be successful for this object
HasUserData
Gets True if this class has any custom information attached to it through UserData.
HiddenPointCount
Gets the number of points that have their Hidden flag set.
IsDeformable
True if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsShallowDuplicate
Is this instance a 'shallow copy'. Shallow copies are no different than regular instances with the exception that they will convert to complete independent 'deep' copies if a non const operation is perform on the instance (something that mutates the internal data)
IsValid
Tests an object to see if it is valid.
Item
Gets the item at the given index.
ObjectType
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount
Gets the amount of user strings.

## Methods (79)

Add(Point3d point, Color color)
Append a new point to the end of the list.
Add(Point3d point, Vector3d normal, Color color,Double value)
Append a new point to the end of the list.
Add(Point3d point, Vector3d normal, Color color)
Append a new point to the end of the list.
Add(Point3d point, Vector3d normal)
Append a new point to the end of the list.
Add(Point3d point)
Append a new point to the end of the list.
AddRange(IEnumerable<Point3d> points, IEnumerable<Color> colors)
Appends a collection of points and normal vectors to this point cloud.
AddRange(IEnumerable<Point3d> points, IEnumerable<Vector3d> normals, IEnumerable<Color> colors, IEnumerable<double> values)
Appends a collection of points, normal vectors, colors, and extra values to this point cloud.
AddRange(IEnumerable<Point3d> points, IEnumerable<Vector3d> normals, IEnumerable<Color> colors)
Appends a collection of points, normal vectors, and colors to this point cloud.
AddRange(IEnumerable<Point3d> points, IEnumerable<Vector3d> normals)
Appends a collection of points and normal vectors to this point cloud.
AddRange(IEnumerable<Point3d> points)
Appends a collection of points to this point cloud.
AppendNew()
Appends a new PointCloudItem to the end of this point cloud.
AsReadOnlyListOfPoints()
Returns an enumerator and list indexer over point cloud locations.
ClearColors()
Destroys the color information in this point cloud.
ClearHiddenFlags()
Destroys the hidden flag information in this point cloud.
ClearNormals()
Destroys the normal vector information in this point cloud.
ClearPointValues()
Destroys the extra value information in this point cloud. Extra values can be used to store a user-defined values, such as intensity.
ClosestPoint(Point3d testPoint)
Returns index of the closest point in the point cloud to a given test point.
ComponentIndex()
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
CreateContourCurves(Point3d contourStart, Point3d contourEnd,Double interval,Double absoluteTolerance)
Creates a planar curves by intersecting a plane with a point cloud.
CreateContourCurves(Point3d startPoint, Point3d endPoint,Double interval,Double absoluteTolerance,Double maxDistance,Double minDistance,Boolean openCurves,Boolean createSpline,Boolean createPolyline,Double fitTolerance)
Creates a planar curves by intersecting a plane with a point cloud.
CreateSectionCurve(Plane plane,Double absoluteTolerance,Double maxDistance,Double minDistance,Boolean openCurves,Boolean createSpline,Boolean createPolyline,Double fitTolerance)
Creates a planar curve by intersecting a plane with a point cloud.
CreateSectionCurve(Plane plane,Double absoluteTolerance)
Creates planar curves by intersecting a plane with a point cloud.
DataCRC(UInt32 currentRemainder)
Returns a CRC calculated from the information that defines the object. This CRC can be used as a quick way to see if two objects are not identical.
DeleteAllUserStrings()
DeleteUserString(String key)
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Dispose(Boolean disposing)
Overridden in order to destroy local display cache information
Duplicate()
Constructs a deep (full) copy of this object.
DuplicateShallow()
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GeometryEquals(GeometryBase first, GeometryBase second)
Determines if two geometries equal one another, in pure geometrical shape. This version only compares the geometry itself and does not include any user data comparisons. This is a comparison by value: for two identical items it will be true, no matter where in memory they may be stored.
GeometryReferenceEquals(GeometryBase one, GeometryBase other)
Determines if two objects are respectively shallow copies, new managed instantiations of the same geometry, or similar internal references to the exact same geometry, both in managed and in unmanaged code.
GetBoundingBox(Plane plane, out Box worldBox)
Aligned Bounding box solver. Gets the plane aligned bounding box.
GetBoundingBox(Plane plane)
Aligned Bounding box solver. Gets the plane aligned bounding box.
GetBoundingBox(Boolean accurate)
Bounding box solver. Gets the world axis aligned bounding box for the geometry.
GetBoundingBox(Transform xform)
Aligned Bounding box solver. Gets the world axis aligned bounding box for the transformed geometry.
GetColors()
Copy all the point colors in this point cloud to an array.
GetEnumerator()
Gets an enumerator that allows to modify each point cloud point.
GetNormals()
Copy all the normal vectors in this point cloud to an array.
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetPoints()
Copy all the point coordinates in this point cloud to an array.
GetPointValues()
Copy all the extra point values in this point cloud to an array. Extra values can be used to store a user-defined value, such as intensity.
GetRandomSubsample(UInt32 numberOfPoints,CancellationToken cancelToken, IProgress<double> progress)
Returns a random subsample of a point cloud.
GetRandomSubsample(UInt32 numberOfPoints)
Returns a random subsample of a point cloud.
GetUnsafeLock(Boolean writable)
Allows the developer to obtain unsafe pointers to the underlying unmanaged data structures of the PointCloud.
GetUserString(String key)
Gets user string from this geometry.
GetUserStrings()
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
Insert(Int32 index, Point3d point, Color color)
Inserts a new point into the point list.
Insert(Int32 index, Point3d point, Vector3d normal, Color color,Double value)
Inserts a new point into the point list.
Insert(Int32 index, Point3d point, Vector3d normal, Color color)
Inserts a new point into the point list.
Insert(Int32 index, Point3d point, Vector3d normal)
Inserts a new point into the point list.
Insert(Int32 index, Point3d point)
Inserts a new point into the point list.
InsertNew(Int32 index)
Inserts a new <b>PointCloudItem</b> at a specific position of the point cloud.
InsertRange(Int32 index, IEnumerable<Point3d> points)
Append a collection of points to this point cloud.
IsValidWithLog(String log)
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
MakeDeformable()
If possible, converts the object into a form that can be accurately modified with "squishy" transformations like projections, shears, an non-uniform scaling.
MemoryEstimate()
Computes an estimate of the number of bytes that this object is using in memory.
Merge(PointCloud other)
Merges, or appends, a specified point cloud into this one.
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
NonConstOperation()
Destroy cache handle
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
OnSwitchToNonConst()
Is called when a non-constant operation occurs.
PointAt(Int32 index)
Returns the location of the point at a specific index.
ReleaseUnsafeLock(PointCloudUnsafeLock pointCloudData)
Updates the PointCloud data with the information that was stored via the <b>PointCloudUnsafeLock</b> .
RemoveAt(Int32 index)
Remove the point at the given index.
RemoveRange(IEnumerable<int> indices)
Removes points at given indices.
Rotate(Double angleRadians, Vector3d rotationAxis, Point3d rotationCenter)
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
Scale(Double scaleFactor)
Scales the object by the specified factor. The scale is centered at the origin.
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
ShrinkWrap(ShrinkWrapParameters parameters)
Returns a ShrinkWrap mesh from this point cloud object.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
Transform(Transform xform)
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
Translate(Double x,Double y,Double z)
Translates the object along the specified vector.
Translate(Vector3d translationVector)
Translates the object along the specified vector.
