# DimStyleTable

DimStyleTable
DimStyleTable class
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→RhinoDocCommonTable<DimensionStyle>→DimStyleTable**


### Derived Classes:

Namespace: Rhino.DocObjects.Tables

## Properties (10)

BuiltInStyles
Creates an array of default AnnotationStyle objects
ComponentType
Returns <b>ModelComponentType.DimStyle</b> .
ComponentType
Returns the actual component type of a table.
Count
Returns the count of all items, including deleted ones.
Current
Returns an instance of the current <b>DimensionStyle</b> .
CurrentDimensionStyle
Do not use. Use the <b>Current</b> property.
CurrentId
CurrentIndex
Document
Document that owns this table.
Item

## Methods (22)

Add(DimensionStyle dimstyle,Boolean reference)
Adds a new DimensionStyle to the document.
Add(String name,Boolean reference)
Adds a new AnnotationStyle to the document. The new AnnotationStyle will be initialized with the current default AnnotationStyle properties.
Add(String name)
Adds a new AnnotationStyle to the document. The new AnnotationStyle will be initialized with the current default AnnotationStyle properties.
Clear()
Marks all items as deleted.
Delete(DimensionStyle item)
Removes an annotation style.
Delete(Int32 index,Boolean quiet)
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Find(Guid styleId,Boolean ignoreDeleted)
Find(String name,Boolean ignoreDeleted)
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindIndex(Int32 index)
Retrieves a DimensionStyle object based on Index. This search type of search is discouraged. We are moving towards using only IDs for all tables.
FindName(String name)
Finds the DimensionStyle with a given name and returns it. None is returned if no DimensionStyle is found.
FindRoot(Guid styleId,Boolean ignoreDeleted)
GetEnumerator()
GetEnumerator()
Returns the enumerator that yields all items.
GetUnusedStyleName()
Get a unique name for a style that does not already exist in the DimStyle table
GetUnusedStyleName(String rootName)
Get a unique name for a dimension style that does not already exist in the DimStyle table
Modify(DimensionStyle dimstyle,AnnotationBase annotation)
Modify(DimensionStyle newSettings,Guid dimstyleId,Boolean quiet)
Modifies dimension style settings.
Modify(DimensionStyle newSettings,Int32 dimstyleIndex,Boolean quiet)
Modifies dimension style settings.
SetCurrent(Int32 index,Boolean quiet)
Sets the <b>Current</b> property.
SetCurrentDimensionStyleIndex(Int32 index,Boolean quiet)
Do not use. Use the <b>SetCurrent</b> method.
