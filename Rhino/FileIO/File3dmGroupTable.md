# File3dmGroupTable

File3dmGroupTable
File3dmGroupTable class
Provides access to groups in the 3dm file.
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→File3dmCommonComponentTable<Group>→File3dmGroupTable**


### Derived Classes:

Namespace: Rhino.FileIO

## Properties (3)

ComponentType
Returns <b>ModelComponentType.Group</b> .
ComponentType
Returns the actual component type of a table.
Count
Returns the count of all items, including deleted ones.

## Methods (13)

Add(T item)
Adds an item.
AddGroup()
Adds a new empty group to the group table.
Clear()
Marks all items as deleted.
Delete(Int32 index)
Flags a component as deleted.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Delete(T item)
Flags a component as deleted.
Dump()
Prepares a text dump of object table.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindIndex(Int32 groupIndex)
Retrieves a Group object based on an index. This search type of search is discouraged. We are moving towards using only IDs for all tables.
FindName(String name)
Finds a Group given its name.
FindNameHash(NameHash nameHash)
Finds a Group given its name hash.
GetEnumerator()
Returns the enumerator that yields all items.
GroupMembers(Int32 groupIndex)
Gets an array of all of the objects in a group.
