# TextFields

TextFields
TextFields class
This Class Processes Text Field Functions

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

TextFields()
Initializes a new instance of the TextFields class

## Methods (48)

Area(String id,String unitSystem)
Returns the area value for a selected object id in a specified unit system
Area(String id)
Returns the area value for a selected object id
BlockAttributeText(String key,String prompt,String defaultValue)
User text associated with a block
BlockDescription(String definitionNameOrId)
Returns a block definition description
BlockInstanceCount(String instanceDefinitionNameOrId)
Returns the number of block instances found in the document with the specified block definition name or the instance reference id.
BlockInstanceName(String blockId)
Returns the block definition name of a block instance Use BlockName Instead
BlockName(String blockId)
Returns the block definition name of a block instance
CurveLength(String id,String unitSystem)
Get length of a curve given a string id in a specified unit system. UnitSystem enumeration as string
CurveLength(String id)
Get length of a curve given a string id
Date()
Current date
Date(String dateFormat,String languageId)
Current Date in a specific format and language
Date(String dateFormat)
Current date in a specified format
DateModified()
Date the document was last edited
DateModified(String dateFormat,String languageId)
Date the document was last edited in a specific format and language in local time
DateModified(String dateFormat)
Date the document was last edited in a specified format
DetailScale(String detailId,String scaleFormat)
Returns a detail views scale
DocumentText(String key)
Return document user string for a given key
FileName()
Return full path to the document
FileName(String options)
Return path to the document
GetInstanceAttributeFields(InstanceDefinition idef)
GetInstanceAttributeFields(String str)
Gets an array of block attribute definitions associated with a TextObject.
GetInstanceAttributeFields(TextObject text)
Gets an array of block attribute definitions associated with a TextObject.
LayerName(String layerId)
Returns the name of a layer based on the layers guid
LayoutUserText(String key)
Returns a value from the active layouts user text strings for the specified key.
LayoutUserText(String layoutId,String key)
Returns user text value from a layout id Key
ModelUnits()
Notes()
Notes for a RhinoDoc
NumPages()
Number of layout pages in a document
ObjectLayer(String id)
Return an object's layer name
ObjectName()
Returns an attached Text objects attribute name.
ObjectName(String id)
Return an object's name
ObjectPageName(String id)
Returns the layout page name the object resides on
ObjectPageNumber(String id)
Returns the layout page number the object resides on
PageHeight()
Return the current layout page height in the layout units
PageName()
Return the current layout page name
PageName(String id)
Return the page name for the specified View ID
PageNumber()
Returns the current layouts page number
PageWidth()
Return the current layout page width in the layout units
PaperName()
Returns the layouts selected paper name example Letter / A4 / A6
PointCoordinate(String pointId,String axis)
returns the location of a 3d point
TryFormat(String text, RhinoDoc doc,String result)
Formats the contents of a text string with field expressions and returns the result
TryParse(String text, RhinoDoc doc, out List<string> result)
Evaluates the contents of a text string with field expressions and returns the result
UserText(String id,String key,String prompt,String defaultValue)
User text associated with an object, block or layout
UserText(String id,String key,String prompt)
User text associated with an object, block or layout
UserText(String id,String key)
User text associated with an object, block or layout
Volume(String id,String opt)
Returns a volume; if the opt param is a bool "true/false" or "1/0" then open objects are inspected or ignored. if the opt param is a unit system as a string "millimeter" then the volume will be returned if the object is closed and in the specified unit system. Open objects return 0
Volume(String id,String unitSystem,String allowOpenObjects)
Returns a volume from an object Id. If allowOpenObjects = False objects which are open will return 0.0 as a volume.
Volume(String id)
Returns the volume for the selected object id open objects return 0 volume
