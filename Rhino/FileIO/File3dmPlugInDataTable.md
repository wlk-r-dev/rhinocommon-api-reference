# File3dmPlugInDataTable

File3dmPlugInDataTable
File3dmPlugInDataTable class
Table of custom data provided by plug-ins

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

Count
Gets the number of <b>File3dmPlugInData</b> objects in this table.
Item
Gets the <b>File3dmPlugInData</b> object at the given index.

## Methods (4)

Clear()
Remove all entries from this table.
Dump()
Prepares a text dump of table.
GetEnumerator()
Gets the enumerator that visits any <b>File3dmPlugInData</b> in this table.
TryRead(File3dmPlugInData pluginData, Func<File3dm, BinaryArchiveReader, bool> dataReader)
Attempts to read a Rhino plug-in's custom data from the <b>File3dm</b> file.
