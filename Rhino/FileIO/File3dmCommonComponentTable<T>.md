# File3dmCommonComponentTable<T>

File3dmCommonComponentTable<T>
File3dmCommonComponentTable<T> class
Provides a base table type that is shared among all File3dm tables.
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→File3dmCommonComponentTable<T>**


### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

ComponentType
Returns the actual component type of a table.
Count
Returns the count of all items, including deleted ones.

## Methods (8)

Add(T item)
Adds an item.
Clear()
Marks all items as deleted.
Delete(Int32 index)
Flags a component as deleted.
Delete(T item)
Flags a component as deleted.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Dump()
Prepares a text dump of object table.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
GetEnumerator()
Returns the enumerator that yields all items.
