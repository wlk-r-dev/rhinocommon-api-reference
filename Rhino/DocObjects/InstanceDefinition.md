# InstanceDefinition

InstanceDefinition
InstanceDefinition class
This is the same as InstanceDefinitionGeometry , but in a Rhino document.
**Inheritence: Rhino.Runtime.CommonObject→Rhino.DocObjects.ModelComponent→Rhino.Geometry.InstanceDefinitionGeometry→InstanceDefinition**


### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (3)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
InstanceDefinitionGeometry()
Initializes a new block definition.

## Properties (45)

ArchiveFileStatus
Returns the archive file status of a linked instance definition.
ComponentStatus
Gets or sets the component status of the model component.
ComponentType
Returns <b>ModelComponentType.InstanceDefinition</b> .
ComponentType
Gets the <b>ModelComponentType</b> for this object. Useful in switch statements.
ComponentType
Returns <b>ModelComponentType.InstanceDefinition</b> .
DeletedName
Gets the name of a component that is deleted.
Description
Gets or sets the description of the definition.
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
Index of this instance definition in the index definition table.
Index
Gets or sets the model component index attribute.
IndexIsLocked
Returns a value indicating whether the component Index is already locked.
InstanceDefinitionModelSerialNumber
When a component is in a model as part of the information required for a linked instance definition, this value identifies the linked instance definition reference model.
IsComponentStatusLocked
The component status itself can be locked. This returns an indication.
IsDeleted
Returns True if this instance definition is deleted. Deleted object are not saved to a file archive.
IsDeleted
True if the component is deleted. Deleted components are kept by the document for undo purposes.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsReference
An object from a work session reference model is reference a reference object and cannot be modified. An object is a reference object if, and only if, it is on a reference layer.
IsReference
Gets a value indicting whether this component is a referenced component. Referenced components are part of referenced documents.
IsSystemComponent
True if this model component is a system constant.
An incomplete list of system constant model components is below:
<ul><li>ON_ModelComponent::Unset</li><li>ON_InstanceDefinition::Empty</li><li>ON_Linetype::Unset</li><li>ON_Linetype::Continuous</li><li>ON_Linetype::ByLayer</li><li>ON_Linetype::ByParent</li><li>ON_Layer::Unset</li><li>ON_Layer::Default</li><li>ON_TextStyle::Unset</li><li>ON_TextStyle::Default</li><li>ON_TextStyle::ByLayer</li><li>ON_TextStyle::ByParent</li><li>ON_DimStyle::Unset</li><li>ON_DimStyle::Default</li><li>ON_DimStyle::DefaultInchDecimal</li><li>ON_DimStyle::DefaultInchFractional</li><li>ON_DimStyle::DefaultFootInchArchitecture</li><li>ON_DimStyle::DefaultMillimeterSmall</li><li>ON_DimStyle::DefaultMillimeterLarge</li><li>ON_DimStyle::DefaultMillimeterArchitecture</li></ul>
IsTenuous
True if this instance definition is from a linked file. It will be saved only if it is referenced by an instance reference object that is in the active geometry list and is being saved. Note that there can be multiple linked instance definitions with references to tenuous instance definitions.
IsValid
Tests an object to see if it is valid.
LayerStyle
Specifies how model components (layers, materials, dimension styles, etc.) from linked instance definition files appear in the active model.
ModelSerialNumber
A value identifying the model that manages this component.
Name
Gets or sets the name
NameIsLocked
Returns a value indicating whether the component Name is already locked.
NamePathSeparator
Returns the string "::". This is the string Rhino uses in layer full path names to separate the names of individual layers.
ObjectCount
Number of objects this definition uses. This counts the objects that are used to define the geometry. This does NOT count the number of references to this instance definition.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
ReferenceModelSerialNumber
When a component is in a model for reference, this value identifies the reference model.
SkipNestedLinkedDefinitions
This property applies when an instance definition is linked. If true, when reading the file that defines the content of the linked instance definition, skip any linked instance definitions found in that file. If false, when reading the file that defines the content of the linked instance definition, recursively load linked instance definitions found in that file.
SourceArchive
Gets the full file path for linked instance definitions.
SourceArchive
Gets the full file path for linked instance definitions.
UnitSystem
Gets the unit system of the instance definition. If the instance definition was imported from another 3dm file, the unit system may differ from that of the document.
UpdateType
Url
Gets or sets the URL or hyperlink of the definition.
UrlDescription
Gets or sets the description of the URL or hyperlink of the definition.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount
Gets the amount of user strings.

## Methods (48)

ClearId()
Resets the HasId property of the model component to false, if possible.
ClearIndex()
Resets the HasIndex property of the model component to false, if possible.
ClearName()
Resets the HasName property of the model component to false, if possible.
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
CreatePreviewBitmap(DefinedViewportProjection definedViewportProjection, DisplayMode displayMode,Size bitmapSize,Boolean applyDpiScaling)
Creates a preview bitmap of the instance definition.
CreatePreviewBitmap(DefinedViewportProjection definedViewportProjection, DisplayMode displayMode,Size bitmapSize)
Creates a preview bitmap of the instance definition.
CreatePreviewBitmap(DefinedViewportProjection definedViewportProjection,Size bitmapSize,Boolean applyDpiScaling)
Creates a wireframe preview bitmap of the instance definition.
CreatePreviewBitmap(DefinedViewportProjection definedViewportProjection,Size bitmapSize)
Creates a wireframe preview bitmap of the instance definition.
CreatePreviewBitmap(Guid definitionObjectId,DefinedViewportProjection viewportProjection, DisplayMode displayMode,Size bitmapSize,Boolean applyDpiScaling)
Creates a preview bitmap of the instance definition.
CreatePreviewBitmap(Guid displayModeId,DefinedViewportProjection viewportProjection,IsometricCamera isometricCamera,Boolean drawDecorations,Size bitmapSize,Boolean applyDpiScaling)
Creates a preview bitmap of the instance definition.
DataCRC(UInt32 currentRemainder)
Increments the Cyclic Redundancy Check value by this instance.
DeleteAllUserStrings()
Deletes all user strings attached to this geometry.
DeleteUserString(String key)
Deletes the user string with the specified key from this geometry.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
Equals(Object obj)
Equality is checked against InstanceDefinition.Id
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GetContainers()
Gets a list of all the InstanceDefinitions that contain a reference this InstanceDefinition.
GetHashCode()
Use Id.GetHashCode()
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetObjectIds()
Returns the unique identifiers of all objects that are part of this instance definition's geometry table.
GetObjects()
Gets an array with the objects that belong to this instance definition.
GetReferences(Int32 wheretoLook)
Gets a list of the CRhinoInstanceObjects (inserts) that contains a reference this instance definition.
GetUserString(String key)
Gets user string from this geometry.
GetUserStrings()
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
InUse(Int32 wheretoLook)
Determines whether the instance definition is referenced.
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
Object(Int32 index)
returns an object used as part of this definition.
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
ToString()
Returns the name of the model component type, and then its name and index.
UseCount()
Returns the number of references of this instance definition in the model. Both top-level references and nested instances are included in the count.
UseCount(Int32 topLevelReferenceCount,Int32 nestedReferenceCount)
Returns the number of references of this instance definition in the model. Both top-level references and nested instances are included in the count.
UsesDefinition(Int32 otherIdefIndex)
Determines if this instance definition contains a reference to another instance definition.
UsesLayer(Int32 layerIndex)
Returns True if some object in the instance definition is on the layer with the specified layer index.
UsesLinetype(Int32 linetypeIndex)
Returns True if some object in the instance definition references the linetype with the specified linetype index.
