# File3dmNamedConstructionPlanes

File3dmNamedConstructionPlanes
File3dmNamedConstructionPlanes class
Provides access to named construction planes in the 3dm file.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

Count
Number of named construction planes in the table.
Item
Gets the named construction plane at an index.

## Methods (10)

Add(ConstructionPlane cplane)
Adds a named construction plane to the table.
Add(String name,Plane plane)
Adds a named construction plane to the table.
Clear()
Removes all named construction planes from the table.
Contains(ConstructionPlane cplane)
Returns an indication of the presence of a named construction plane in the table.
CopyTo(ConstructionPlane[] array,Int32 arrayIndex)
Copies the content of the table to an array.
Delete(ConstructionPlane cplane)
Deletes a named construction plane from the table.
Delete(Int32 index)
Remove a named construction plane from the table.
FindName(String name)
Finds a named construction plane given its name.
GetEnumerator()
Gets an enumerator that yields all construction planes in this collection.
IndexOf(ConstructionPlane cplane)
Returns the index of a named construction plane.
