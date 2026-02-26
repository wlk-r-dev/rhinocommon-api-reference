# StdVectorFloat

StdVectorFloat
StdVectorFloat class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (4)

StdVectorFloat()
Initializes a new <b>StdVectorFloat</b> class.
StdVectorFloat(IEnumerable<float> values)
Initializes a new <b>SimpleArrayFloat</b> class
StdVectorFloat(StdVectorFloat other)
Initializes a new <b>StdVectorFloat</b> with the contents of another SimpleArrayFloat.
StdVectorFloat(ulong initialSize)
Initializes a new <b>StdVectorFloat</b> class. Initial size of the array - all values are set to zero.

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (6)

ConstPointer()
Gets the constant (immutable) pointer of this array.
CopyTo(StdVectorFloat other)
Copies the contents of a <b>StdVectorFloat</b> into another SimpleArrayFloat.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Memory()
Return the raw data.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
