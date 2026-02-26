# NameHash

NameHash
NameHash class
Contains information that is useful to uniquely identify an object name. This object is immutable.
This object is immutable.

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (5)

NameHash(NameHash other)
Constructs a copy of a content hash.
NameHash(string name, Guid parentId, bool ignoreCase)
Creates a new NameHash, representing a piece of text.
NameHash(string name, Guid parentId, ModelComponentType type)
Creates a new NameHash, representing a piece of text.
NameHash(string name, Guid parentId)
Creates a new NameHash, representing a piece of text.
NameHash(string name)
Creates a new NameHash, representing a piece of text.

## Properties (3)

MappedCodePoints
Gets the NameHash flags. In some cases = number of mapped code points.
ParentId
Only useful if this participates in a tree structure, as with layers.
Sha1Hash
Gets the 20-bytes long SHA-1 hash of ordinal minimum mapped Unicode (UTF-32) code points.

## Methods (5)

Clone()
Creates a copy of this name hash. Because content hash is immutable, this can be used as a deep copy.
CreateFilePathHash(String path)
Creates a new NameHash, representing the name of a file.
Equals(NameHash other)
Determines if another name hash has the same value.
Equals(Object obj)
Determines if another object is a name hash with same value.
GetHashCode()
Gets an hash code for this name hash. Two equal content hashes have equal hash code. The other way around might not be true.

## Operators (2)

!=
Determines if two NameHash instances are different by value.
==
Determines if two NameHash instances are equal by value.
