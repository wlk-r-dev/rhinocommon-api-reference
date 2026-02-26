# File3dmStringTable

File3dmStringTable
File3dmStringTable class
Provides access to document strings in the 3dm file.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

Count
Returns the number of document strings in the 3dm file.
DocumentUserTextCount
Returns the number of Section/Entry-style key values.

## Methods (10)

Delete(String key)
Removes a document string from the 3dm file.
Delete(String section,String entry)
Removes document strings from the 3dm file.
GetEntryNames(String section)
Return list of all entry names for a given section of document strings in the 3dm file.
GetKey(Int32 i)
Returns a key value at a given index.
GetSectionNames()
Returns a list of all the section names for document strings in the 3dm file.
By default a section name is a key that is prefixed with a string separated by a backslash.
GetValue(Int32 i)
Returns a string value at a given index.
GetValue(String key)
Returns a string value at a key.
GetValue(String section,String entry)
Returns a string value given a section and entry.
SetString(String key,String value)
Adds or sets a a document string in the 3dm file.
SetString(String section,String entry,String value)
Adds or sets a document string in the 3dm file.
