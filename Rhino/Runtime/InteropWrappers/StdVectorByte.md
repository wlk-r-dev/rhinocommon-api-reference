# StdVectorByte

StdVectorByte
StdVectorByte class
Wrapper for std::vector. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (4)

StdVectorByte()
Initializes a new <b>SimpleArrayByte</b> class.
StdVectorByte(IEnumerable<byte> values)
Initializes a new <b>StdVectorByte</b> class
StdVectorByte(StdVectorByte other)
Initializes a new <b>SimpleArrayByte</b> with the contents of another SimpleArrayByte.
StdVectorByte(ulong initialSize)
Initializes a new <b>SimpleArrayByte</b> class. Initial size of the array - all values are set to zero.

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (6)

ConstPointer()
Gets the constant (immutable) pointer of this vector.
CopyTo(StdVectorByte other)
Copies the contents of a <b>StdVectorByte</b> into another StdVectorByte.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Memory()
Return the raw data.
NonConstPointer()
Gets the non-constant pointer (for modification) of this vector.
ToArray()
Returns the managed counterpart of the unmanaged array.
