# File3dmRenderTexture

File3dmRenderTexture
File3dmRenderTexture class
**Inheritence: Rhino.Runtime.CommonObject→Rhino.DocObjects.ModelComponent→Rhino.FileIO.File3dmRenderContent→File3dmRenderTexture**


### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (2)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.

## Properties (47)

AutoDelete
True if the content is automatically deleted when not in use.
Children
ChildSlotName
The render content's child slot name.
ComponentStatus
Gets or sets the component status of the model component.
ComponentType
Gets the <b>ModelComponentType</b> for this object. Useful in switch statements.
ComponentType
Returns <b>ModelComponentType.RenderContent</b> .
DeletedName
Gets the name of a component that is deleted.
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
File3dmParent
The parent File3dm of the entire hierarchy.
Filename
If the texture has a file name, returns that file name. Otherwise returns an empty string.
GroupId
The content's group id.
HasId
Returns a value indicating whether the component has an ID.
HasIndex
Returns a value indicating whether the component has an Index.
HasName
Returns a value indicating whether the component has a Name.
HasUserData
Gets True if this class has any custom information attached to it through UserData.
Hidden
True if the content is hidden.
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
IsChild
True if this is a child of another render content (i.e., has a parent; is not top-level).
IsComponentStatusLocked
The component status itself can be locked. This returns an indication.
IsDeleted
True if the component is deleted. Deleted components are kept by the document for undo purposes.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsReference
Gets a value indicting whether this component is a referenced component. Referenced components are part of referenced documents.
IsSystemComponent
True if this model component is a system constant.
An incomplete list of system constant model components is below:
<ul><li>ON_ModelComponent::Unset</li><li>ON_InstanceDefinition::Empty</li><li>ON_Linetype::Unset</li><li>ON_Linetype::Continuous</li><li>ON_Linetype::ByLayer</li><li>ON_Linetype::ByParent</li><li>ON_Layer::Unset</li><li>ON_Layer::Default</li><li>ON_TextStyle::Unset</li><li>ON_TextStyle::Default</li><li>ON_TextStyle::ByLayer</li><li>ON_TextStyle::ByParent</li><li>ON_DimStyle::Unset</li><li>ON_DimStyle::Default</li><li>ON_DimStyle::DefaultInchDecimal</li><li>ON_DimStyle::DefaultInchFractional</li><li>ON_DimStyle::DefaultFootInchArchitecture</li><li>ON_DimStyle::DefaultMillimeterSmall</li><li>ON_DimStyle::DefaultMillimeterLarge</li><li>ON_DimStyle::DefaultMillimeterArchitecture</li></ul>
IsTopLevel
True if this is a top-level render content (i.e., has no parent; is not a child).
IsValid
Tests an object to see if it is valid.
Kind
the kind of render content as a string.
ModelSerialNumber
A value identifying the model that manages this component.
Name
Gets or sets the name
NameIsLocked
Returns a value indicating whether the component Name is already locked.
NamePathSeparator
Returns the string "::". This is the string Rhino uses in layer full path names to separate the names of individual layers.
Notes
The content's notes.
Parent
The parent content or None if this is the top level object.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
PlugInId
The content's plug-in id.
Reference
True if the content is a reference content.
ReferenceModelSerialNumber
When a component is in a model for reference, this value identifies the reference model.
RenderEngineId
The content's render-engine id.
Tags
The content's tags.
TopLevel
The top-level parent content. Returns this if this is the top-level item.
TypeId
The unique id of the content type.
TypeName
The internal name of the content type.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.

## Methods (31)

ChildSlotOn(String child_slot_name)
True if a particular child slot is 'on'.
ClearId()
Resets the HasId property of the model component to false, if possible.
ClearIndex()
Resets the HasIndex property of the model component to false, if possible.
ClearName()
Resets the HasName property of the model component to false, if possible.
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
DataCRC(UInt32 currentRemainder)
Increments the Cyclic Redundancy Check value by this instance.
DeleteChild(String child_slot_name)
Deletes any existing child with the specified child slot name. True if successful, else false.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
FindChild(String child_slot_name)
The child with the specified child slot name, or None if no such child exists.
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetParameter(String param)
Gets a named parameter. The parameter value or None if not found.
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
SetParameter(String param,Object value)
Sets a named parameter. True if the parameter was set, else false.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
ToString()
Returns the name of the model component type, and then its name and index.
ToTexture()
Get a simulated texture that approximates this texture's appearance.
XML(Boolean recursive)
Gets the render content's state as an XML string.
