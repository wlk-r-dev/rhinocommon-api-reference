# Material

Material
Material class
**Inheritence: Rhino.Runtime.CommonObject→Rhino.DocObjects.ModelComponent→Material**


### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (4)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
Material()
Material(Material other)

## Properties (61)

AlphaTransparency
AmbientColor
ComponentStatus
Gets or sets the component status of the model component.
ComponentType
Returns <b>ModelComponentType.RenderMaterial</b> .
ComponentType
Gets the <b>ModelComponentType</b> for this object. Useful in switch statements.
DefaultMaterial
DeletedName
Gets the name of a component that is deleted.
DiffuseColor
DisableLighting
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
EmissionColor
FresnelIndexOfRefraction
Gets or sets the Fresnel index of refraction of the material, default is 1.56
FresnelReflections
Gets or sets if Fresnel reflections are used.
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
IndexOfRefraction
Gets or sets the index of refraction of the material, generally >= 1.0 (speed of light in vacuum)/(speed of light in material)
InstanceDefinitionModelSerialNumber
When a component is in a model as part of the information required for a linked instance definition, this value identifies the linked instance definition reference model.
IsComponentStatusLocked
The component status itself can be locked. This returns an indication.
IsDefaultMaterial
By default Rhino layers and objects are assigned the default rendering material.
IsDeleted
Deleted materials are kept in the runtime material table so that undo will work with materials. Call IsDeleted to determine to determine if a material is deleted.
IsDeleted
True if the component is deleted. Deleted components are kept by the document for undo purposes.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsPhysicallyBased
IsReference
Rhino allows multiple files to be viewed simultaneously. Materials in the document are "normal" or "reference". Reference materials are not saved.
IsReference
Gets a value indicting whether this component is a referenced component. Referenced components are part of referenced documents.
IsSystemComponent
True if this model component is a system constant.
An incomplete list of system constant model components is below:
<ul><li>ON_ModelComponent::Unset</li><li>ON_InstanceDefinition::Empty</li><li>ON_Linetype::Unset</li><li>ON_Linetype::Continuous</li><li>ON_Linetype::ByLayer</li><li>ON_Linetype::ByParent</li><li>ON_Layer::Unset</li><li>ON_Layer::Default</li><li>ON_TextStyle::Unset</li><li>ON_TextStyle::Default</li><li>ON_TextStyle::ByLayer</li><li>ON_TextStyle::ByParent</li><li>ON_DimStyle::Unset</li><li>ON_DimStyle::Default</li><li>ON_DimStyle::DefaultInchDecimal</li><li>ON_DimStyle::DefaultInchFractional</li><li>ON_DimStyle::DefaultFootInchArchitecture</li><li>ON_DimStyle::DefaultMillimeterSmall</li><li>ON_DimStyle::DefaultMillimeterLarge</li><li>ON_DimStyle::DefaultMillimeterArchitecture</li></ul>
IsValid
Tests an object to see if it is valid.
MaterialIndex
MaxShine
ModelSerialNumber
A value identifying the model that manages this component.
Name
Name
Gets or sets the name
NameIsLocked
Returns a value indicating whether the component Name is already locked.
NamePathSeparator
Returns the string "::". This is the string Rhino uses in layer full path names to separate the names of individual layers.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
PhysicallyBased
PreviewColor
Very simple preview color function for GUIs.
RDKMaterialID
Gets the RDK material ID.
ReferenceModelSerialNumber
When a component is in a model for reference, this value identifies the reference model.
ReflectionColor
ReflectionGlossiness
Gets or sets the reflection glossiness.
Reflectivity
Gets or sets how reflective a material is, 0f is no reflection 1f is 100% reflective.
RefractionGlossiness
Gets or sets the refraction glossiness.
RenderMaterial
Get the RenderMaterial related to this Material. Will create a new RenderMaterial if none exists. This can happen for older documents.
RenderMaterialInstanceId
RenderPlugInId
The Id of the RenderPlugIn that is associated with this material.
Shine
Gets or sets the shine factor of the material.
SpecularColor
Transparency
Gets or sets the transparency of the material (0.0 = opaque to 1.0 = transparent)
TransparentColor
UseCount
Number of objects and layers that use this material.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount

## Methods (50)

ClearId()
Resets the HasId property of the model component to false, if possible.
ClearIndex()
Resets the HasIndex property of the model component to false, if possible.
ClearMaterialChannels()
Removes all material channels
ClearName()
Resets the HasName property of the model component to false, if possible.
CommitChanges()
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
CopyFrom(Material other)
DataCRC(UInt32 currentRemainder)
Increments the Cyclic Redundancy Check value by this instance.
Default()
Set material to default settings.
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
GetBitmapTexture()
GetBumpTexture()
Gets the bump texture of this material.
GetEnvironmentTexture()
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetTexture(TextureType which)
Get the texture that corresponds with the specified texture type for this material.
GetTextures()
Get array of textures that this material uses
GetTransparencyTexture()
GetUserString(String key)
Gets a user string.
GetUserStrings()
Gets an independent copy of the collection of (user text key, user text value) pairs attached to this object.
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
MaterialChannelIdFromIndex(Int32 material_channel_index)
Finds id of the material channel at given index.
MaterialChannelIndexFromId(Guid material_channel_id,Boolean bAddIdIfNotPresent)
Finds index of the material channel that refers to a material channel with the given id. Optionally adds channel if one is not found.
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
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
SetBitmapTexture(String filename)
SetBitmapTexture(Texture texture)
SetBumpTexture(String filename)
SetBumpTexture(Texture texture)
SetEnvironmentTexture(String filename)
SetEnvironmentTexture(Texture texture)
SetTexture(Texture texture, TextureType which)
Set the texture that corresponds with the specified texture type for this material.
SetTransparencyTexture(String filename)
SetTransparencyTexture(Texture texture)
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
ToPhysicallyBased()
ToString()
Returns the name of the model component type, and then its name and index.
