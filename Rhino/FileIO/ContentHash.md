# ContentHash

ContentHash
ContentHash class
Contains information that is useful to uniquely identify an object. This object is immutable.
This object is immutable.

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

ContentHash(ContentHash other)
Constructs a copy of a content hash.

## Properties (4)

ByteCount
Gets the length of the content, in bytes.
HashTime
Gets the hash time, rounded to seconds.
Sha1ContentHash
Gets the 20-bytes long SHA1 hash of the content.
Sha1NameHash
Gets the 20-bytes long SHA1 hash of the name.

## Methods (5)

Clone()
Creates a copy of this content hash. Because content hash is immutable, this can be used as a deep copy.
CreateFromFile(String path)
Creates a new ContentHash, representing the content of a file.
Equals(ContentHash other)
Determines if another content hash has the same value.
Equals(Object obj)
Determines if another object is a content hash with same value.
GetHashCode()
Gets an hash code for this content hash. Two equal content hashes have equal hash code. The other way around might not be true.

## Operators (2)

!=
Determines if two ContentHash instances are different by value.
==
Determines if two ContentHash instances are equal by value.
