# Linetype

Linetype
Linetype class
**Inheritence: Rhino.Runtime.CommonObject→Rhino.DocObjects.ModelComponent→Linetype**


### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (4)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
Linetype()
Linetype(Linetype other)

## Properties (43)

AlwaysModelDistances
Linetype patterns and widths are typically interpreted as distances on the printed output when printing. In this case AlwaysModelDistances is False (default). When set to true, the linetype pattern and width will be interpreted as being in world distances. This is useful for cases like modeling a road as a single curve.
ComponentStatus
Gets or sets the component status of the model component.
ComponentType
Returns <b>ModelComponentType.LinePattern</b> .
ComponentType
Gets the <b>ModelComponentType</b> for this object. Useful in switch statements.
DeletedName
Gets the name of a component that is deleted.
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
HasId
Returns a value indicating whether the component has an ID.
HasIndex
Returns a value indicating whether the component has an Index.
HasName
Returns a value indicating whether the component has a Name.
HasUserData
Gets True if this class has any custom information attached to it through UserData.
Id
Gets or sets the ID of the current instance.
IdIsLocked
Returns a value indicating whether the component ID is already locked.
Index
Gets or sets the model component index attribute.
IndexIsLocked
Returns a value indicating whether the component Index is already locked.
InstanceDefinitionModelSerialNumber
When a component is in a model as part of the information required for a linked instance definition, this value identifies the linked instance definition reference model.
InUse
Returns True if the linetype is in use by a Rhino object, a layer, an instance definition, or a section style.
IsComponentStatusLocked
The component status itself can be locked. This returns an indication.
IsDeleted
Gets a value indicating whether this linetype has been deleted and is currently in the Undo buffer.
IsDeleted
True if the component is deleted. Deleted components are kept by the document for undo purposes.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsModified
True if this linetype has been modified by LinetypeTable.ModifyLinetype() and the modifications can be undone.
IsPatternLocked
Returns True if the pattern is locked and cannot be modified.
IsReference
Gets a value indicting whether this linetype is a referenced linetype. Referenced linetypes are part of referenced documents.
IsReference
Gets a value indicting whether this component is a referenced component. Referenced components are part of referenced documents.
IsSystemComponent
True if this model component is a system constant.
An incomplete list of system constant model components is below:
<ul><li>ON_ModelComponent::Unset</li><li>ON_InstanceDefinition::Empty</li><li>ON_Linetype::Unset</li><li>ON_Linetype::Continuous</li><li>ON_Linetype::ByLayer</li><li>ON_Linetype::ByParent</li><li>ON_Layer::Unset</li><li>ON_Layer::Default</li><li>ON_TextStyle::Unset</li><li>ON_TextStyle::Default</li><li>ON_TextStyle::ByLayer</li><li>ON_TextStyle::ByParent</li><li>ON_DimStyle::Unset</li><li>ON_DimStyle::Default</li><li>ON_DimStyle::DefaultInchDecimal</li><li>ON_DimStyle::DefaultInchFractional</li><li>ON_DimStyle::DefaultFootInchArchitecture</li><li>ON_DimStyle::DefaultMillimeterSmall</li><li>ON_DimStyle::DefaultMillimeterLarge</li><li>ON_DimStyle::DefaultMillimeterArchitecture</li></ul>
IsValid
Tests an object to see if it is valid.
LineCapStyle
Defines how the ends of open curves should be drawn
LineJoinStyle
Defines how the corners of curves should be drawn
LinetypeIndex
The index of this linetype.
ModelSerialNumber
A value identifying the model that manages this component.
Name
The name of this linetype.
Name
Gets or sets the name
NameIsLocked
Returns a value indicating whether the component Name is already locked.
NamePathSeparator
Returns the string "::". This is the string Rhino uses in layer full path names to separate the names of individual layers.
PatternLength
Total length of one repeat of the pattern.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
ReferenceModelSerialNumber
When a component is in a model for reference, this value identifies the reference model.
SegmentCount
Number of segments in the pattern.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount
Gets the amount of user strings.
Width
Base width for this linetype
WidthUnits
Unit system that widths are defined in. UnitSystem.None is default and means that the width is defined in pixels.

## Methods (44)

AppendSegment(Double length,Boolean isSolid)
Adds a segment to the pattern.
ClearId()
Resets the HasId property of the model component to false, if possible.
ClearIndex()
Resets the HasIndex property of the model component to false, if possible.
ClearName()
Resets the HasName property of the model component to false, if possible.
CommitChanges()
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
CreateFromPatternString(String patternString,Boolean millimeters)
Creates a linetype from a pattern string. Values greater than zero represent line segments, and values less than or equal to zero represents space segments.
DataCRC(UInt32 currentRemainder)
Increments the Cyclic Redundancy Check value by this instance.
Default()
Set linetype to default settings.
DeleteAllUserStrings()
DeleteUserString(String key)
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
DuplicateLinetype()
Duplicates a linetype, clears the name, id, and locked bits.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetSegment(Int32 index,Double length,Boolean isSolid)
Gets the segment information at a index.
GetTaperPoints()
Taper points are positions/width combinations along the length of a curve
GetUserString(String key)
Gets user string from this geometry.
GetUserStrings()
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
IsValidComponentName(String name)
Tests for a valid model component name.
IsValidWithLog(String log)
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
LockId()
Locks the component Id property.
LockIndex()
Locks the component Index property.
LockName()
Locks the component Name property.
ModelComponentTypeIgnoresCase(ModelComponentType type)
Informs the developer if a particular model component type will require case-ignoring searching within a document. This is currently True with groups; False otherwise.
ModelComponentTypeIncludesParent(ModelComponentType type)
Informs the developer if a particular model component type will include the hash of the parent.
ModelComponentTypeRequiresUniqueName(ModelComponentType type)
Informs the developer if a particular model component type will require uniqueness within a document. This is currently True with render materials and model geometry; False otherwise.
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
PatternString(Boolean millimeters)
Returns a string that represents the pattern of the linetype, which can be used in user interface. Values greater than zero represent line segments, and values less than or equal to zero represent space segments.
ReadFromFile(String path)
Reads linetypes from either a Rhino .3dm file or an AutoCAD .lin file.
RemoveSegment(Int32 index)
Removes a segment in the linetype.
RemoveTaper()
Remove taper information for stroke
SetSegment(Int32 index,Double length,Boolean isSolid)
Sets the length and type of the segment at index.
SetSegments(IEnumerable<double> segments)
Set all segments.
SetTaper(Double startWidth, Point2d taperPoint,Double endWidth)
Set taper for this linetype width a single internal taper point
SetTaper(Double startWidth,Double endWidth)
Set taper to a simple start width / end width
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
ToString()
Returns the name of the model component type, and then its name and index.
