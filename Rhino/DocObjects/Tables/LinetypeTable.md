# LinetypeTable

LinetypeTable
LinetypeTable class
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→RhinoDocCommonTable<Linetype>→LinetypeTable**


### Derived Classes:

Namespace: Rhino.DocObjects.Tables

## Properties (15)

ActiveCount
Returns number of linetypes in the linetypes table, excluding deleted linetypes.
ByLayerLinetypeName
Returns the text name of the by-layer linetype.
ByParentLinetypeName
Returns the text name of the by-parent linetype.
ComponentType
ComponentType
Returns the actual component type of a table.
ContinuousLinetypeName
Returns the text name of the continuous linetype.
Count
Returns number of linetypes in the linetypes table, including deleted linetypes.
Count
Returns the count of all items, including deleted ones.
CurrentLinetype
Returns reference to the current linetype. Note that this reference may become invalid after a call to AddLinetype().
CurrentLinetypeIndex
At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. If the current linetype source is LinetypeFromLayer the object's layer's linetype is used instead.
CurrentLinetypeSource
Source used by an object to determine its current linetype to be used by new objects.
Document
Document that owns this table.
Document
Document that owns this table.
Item
Conceptually, the linetype table is an array of linetypes. The operator[] can be used to get individual linetypes. A linetype is either active or deleted and this state is reported by Linetype.IsDeleted.
LinetypeScale
For display in Rhino viewports, the linetypes are scaled by a single scale factor for all viewports. This is not used for printing, where all linetype patterns are scaled to print in their defined size 1:1 on the paper.

## Methods (25)

Add(Linetype linetype)
Adds a new linetype with specified definition to the linetype table.
Add(String name, IEnumerable<double> segmentLengths)
Adds a new linetype with specified definition to the linetype table.
AddReferenceLinetype(Linetype linetype)
Adds a reference linetypes that will not be saved in files.
Clear()
Marks all items as deleted.
Delete(IEnumerable<int> indices,Boolean quiet)
Deletes multiple linetypes.
Delete(Linetype item)
Delete(Int32 index,Boolean quiet)
Deletes linetype.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Find(Guid id,Boolean ignoreDeletedLinetypes)
Finds a linetype with a matching ID.
Find(String name,Boolean ignoreDeletedLinetypes)
Obsolete. Use the other overload.
Find(String name)
Finds the linetype with a given name.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindIndex(Int32 index)
Retrieves a Linetype object based on Index. This search type of search is discouraged. We are moving towards using only IDs for all tables.
FindName(String name)
Finds the linetype with a given name.
GetEnumerator()
GetEnumerator()
Returns the enumerator that yields all items.
GetUnusedLinetypeName()
Gets unused linetype name used as default when creating new linetypes.
GetUnusedLinetypeName(Boolean ignoreDeleted)
Obsolete. Use the other overload. Gets unused linetype name used as default when creating new linetypes.
LinetypeIndexForObject(RhinoObject rhinoObject)
Returns the effective linetype index to be used to find the linetype definition to draw an object. If an object's linetype source is LinetypeFromObject, the linetype index in the object's attributes is used. If an object's linetype source is LinetypeFromLayer the linetype index from the object's layer is used.
LoadDefaultLinetypes()
Fills in the linetype table with any default linetypes not already included.
LoadDefaultLinetypes(Boolean ignoreDeleted)
Fills in the linetype table with any default linetypes not already included.
Modify(Linetype linetype,Int32 index,Boolean quiet)
Modify linetype settings.
SetCurrentLinetypeIndex(Int32 linetypeIndex,Boolean quiet)
At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. The current linetype is never deleted.
Undelete(Int32 index)
Restores a linetype that has been deleted.
UndoModify(Int32 index)
If the linetype has been modified and the modification can be undone, then UndoModify() will restore the linetype to its previous state.
