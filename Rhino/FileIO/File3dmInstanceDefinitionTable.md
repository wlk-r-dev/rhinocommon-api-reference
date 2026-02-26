# File3dmInstanceDefinitionTable

File3dmInstanceDefinitionTable
File3dmInstanceDefinitionTable class
Provides access to instance (block) definitions in the 3dm file.
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→File3dmCommonComponentTable<InstanceDefinitionGeometry>→File3dmInstanceDefinitionTable**


### Derived Classes:

Namespace: Rhino.FileIO

## Properties (3)

ComponentType
Returns <b>ModelComponentType.InstanceDefinition</b> .
ComponentType
Returns the actual component type of a table.
Count
Returns the count of all items, including deleted ones.

## Methods (15)

Add(String name,String description, Point3d basePoint, GeometryBase geometry, ObjectAttributes attributes)
Adds an instance definition to the instance definition table.
Add(String name,String description, Point3d basePoint, IEnumerable<GeometryBase> geometry, IEnumerable<ObjectAttributes> attributes)
Adds an instance definition to the instance definition table.
Add(String name,String description, Point3d basePoint, IEnumerable<GeometryBase> geometry)
Adds an instance definition to the instance definition table.
Add(String name,String description,String url,String urlTag, Point3d basePoint, IEnumerable<GeometryBase> geometry, IEnumerable<ObjectAttributes> attributes)
Adds an instance definition to the instance definition table.
Add(T item)
Adds an item.
AddLinked(String filename,String name,String description)
Adds a linked instance definition to the instance definition table.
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
FindName(String name)
Finds an InstanceDefinitionGeometry given its name.
FindNameHash(NameHash nameHash)
Finds a InstanceDefinitionGeometry given its name hash.
GetEnumerator()
Returns the enumerator that yields all items.
