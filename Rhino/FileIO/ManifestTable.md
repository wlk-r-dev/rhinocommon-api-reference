# ManifestTable

ManifestTable
ManifestTable class
Maintains an index to every model component that is in the 3dm file. This is the "more comprehensive" table that contains all objects in all other tables.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (4)

ComponentType
Returns <b>ModelComponentType.Mixed</b> .
Count
Total number of items in the manifest, including deleted items.
LongCount
Total number of items in the manifest, including deleted items.
Parent
Returns the parent object. This is the RhinoDoc, or the File3md file.

## Methods (17)

ActiveObjectCount(ModelComponentType type)
Total number of items in the manifest, including deleted items.
Clear()
Marks all items as deleted.
Contains(ModelComponent item)
Determines if an items is contained in this table.
CopyTo(ModelComponent[] array,Int32 arrayIndex)
Copies the content of this table to an array.
FindId(Guid id, ModelComponentType type)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindIndex(Int32 index, ModelComponentType type)
Uses the index to find a model component. The index is the value that is stored in the .Index property.
FindIndex(Int32 index)
Uses the index to find a model component. The index is the value that is stored in the .Index property.
FindName(String name, ModelComponentType type,Guid parent)
Uses the name to find a model component. The name is the value that is stored in the .Name property. Deleted objects have no name.
FindName(String name,Guid parent)
Uses the name to find a model component. The name is the value that is stored in the .Name property. Deleted objects have no name.
FindNameHash(NameHash nameHash, ModelComponentType type)
Uses the hash of the name to find a model component. Deleted objects have no name.
FindNameHash(NameHash nameHash)
Uses the hash of the name to find a model component. Deleted objects have no name.
GetEnumerator()
Visits all model components in the document, including default ones.
GetEnumerator()
Visits all model components in the document, including default ones.
GetEnumerator(ModelComponentType type)
Returns an enumerators that yields all model components, including default ones, relating to a particular type.
GetModelComponentTypeFromGenericType()
Returns the result of the ComponentType property of a ModelComponent.
