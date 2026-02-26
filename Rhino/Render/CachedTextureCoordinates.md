# CachedTextureCoordinates

CachedTextureCoordinates
CachedTextureCoordinates class
Used for cached texture coordinates
**Inheritence: Rhino.Runtime.CommonObject→CachedTextureCoordinates**


### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.

## Properties (12)

Count
Number of cached coordinates.
Dim
Coordinate dimension: 2 = UV, 3 = UVW
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
HasUserData
Gets True if this class has any custom information attached to it through UserData.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsReadOnly
This collection is always read-only
IsValid
Tests an object to see if it is valid.
Item
Gets the element at the specified index. Never call the set method, it will always throw a NotSupportedException because this list is read-only.
MappingId
The texture mapping Id.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.

## Methods (17)

ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
Contains(Point3d item)
Determines whether this collection contains a specific value.
CopyTo(Point3d[] array,Int32 arrayIndex)
Copies the elements of the this collection to an System.Array, starting at a particular System.Array index.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GetEnumerator()
Returns an enumerator that iterates through this collection.
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
IndexOf(Point3d item)
Determines the index of a specific point in this collection.
IsValidWithLog(String log)
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
TryGetAt(Int32 index,Double u,Double v,Double w)
Use this method to iterate the cached texture coordinate array.
