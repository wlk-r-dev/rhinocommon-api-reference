# CommonComponentTable<T>

CommonComponentTable<T>
CommonComponentTable<T> class
Provides a base table type that encompasses all document tables, both in RhinoDoc and File3dm.
Derived Classes: RhinoDocCommonTable<T>, File3dmCommonComponentTable<T>
Namespace: Rhino.FileIO

## Properties (2)

ComponentType
Returns the actual component type of a table.
Count
Returns the count of all items, including deleted ones.

## Methods (4)

Clear()
Marks all items as deleted.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
GetEnumerator()
Returns the enumerator that yields all items.
