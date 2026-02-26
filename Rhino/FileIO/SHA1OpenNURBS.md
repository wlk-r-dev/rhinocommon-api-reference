# SHA1OpenNURBS

SHA1OpenNURBS
SHA1OpenNURBS class
Provides the OpenNURBS implementation of SHA1. This class is provided only with the purpose of hashing. It is not meant to be used for any cryptographic purpose.
**Inheritence: SHA1→SHA1OpenNURBS**


### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

SHA1OpenNURBS()
Constructs a new instance of the SHA1 algorithm.

## Methods (6)

Dispose(Boolean disposing)
Reclaims unmanaged resources used by this instance, and invalidates the instance. After calling this method, all other methods will always call ObjectDisposedException.
FileSystemPathHash(String path,Boolean? ignoreCase)
Computes the SHA1 hash of a file system path, converted to UTF8.
These file system paths have identical values of FileSystemPathHash():
/x/y/z/name.ext
\x\y\z\name.ext
/x//y//z/name.ext
/x/y/a/b/c/../../../z/name.ext
/X/Y/Z/NAME.EXT (When ignoreCase is true)
HashCore(Byte[] array,Int32 start,Int32 length)
Advances the hash by an input array.
HashFinal()
Returns the currently computed hash.
Initialize()
Resets this instance of the algorithm, so that it can be used again. It is not required to call this method after creation.
StringHash(String input)
Computes the SHA1 hash of a string, converted to UTF8.
