# StdVectorGuid

StdVectorGuid
StdVectorGuid class
Wrapper for std::vector. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

StdVectorGuid()
Initializes a new <b>StdVectorGuid</b> class.
StdVectorGuid(IEnumerable<Guid> values)
Initializes a new <b>StdVectorGuid</b> class

## Properties (2)

Count
Gets the amount of elements in this vector.
this[ulong
Get the Guid at index

## Methods (5)

Append(Guid uuid)
Appends a new <b>Guid</b> at the end of this vector.
ConstPointer()
Gets the constant (immutable) pointer of this vector.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this vector.
ToArray()
Returns the managed counterpart of the unmanaged vector.
