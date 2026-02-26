# File3dmViewTable

File3dmViewTable
File3dmViewTable class
Provides access to views in the 3dm file.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

Count
Gets the amount of items in the table.
Item
Gets the view info at an index. The set method always throws NotSupportedException.

## Methods (9)

Add(ViewInfo item)
Adds a
Clear()
Removes all items from the table.
Contains(ViewInfo item)
Returns an indication of the presence of a view in the table.
CopyTo(ViewInfo[] array,Int32 arrayIndex)
Copies the content of the table to an array.
Delete(ViewInfo item)
Deletes an item.
Delete(Int32 index)
Removes an item.
FindName(String name)
Finds a ViewInfo given its name.
GetEnumerator()
Returns an enumerator that yields all views in the table.
IndexOf(ViewInfo item)
Returns the index of the current ViewInfo.
