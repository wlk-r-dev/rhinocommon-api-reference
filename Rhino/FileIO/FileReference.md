# FileReference

FileReference
FileReference class
Manages a reference to an existing or non-existing file, using either or both absolute or relative paths. Once constructed, this class is immutable.

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FileReference(string fullPath, string relativePath, ContentHash hash, FileReferenceStatus status)
Constructs a new instance of the FileReference class, given a fullPath, a relativePath a content hash and a status value.

## Properties (5)

ContentHash
Gets the content hash.
FullPath
Gets the absolute path of this file reference.
FullPathStatus
Gets the file reference status.
IsSet
Returns an indication of the fact that the reference is actually set to a non-None value.
RelativePath
Gets the relative path of this file reference.

## Methods (3)

CreateFromFullAndRelativePaths(String fullPath,String relativePath)
Returns a new file reference. This returns a new instance even if the path does not exist.
CreateFromFullPath(String fullPath)
Returns a new file reference. This returns a new instance even if the path does not exist.
Dispose()
Reclaims unmanaged resources used by this object.
