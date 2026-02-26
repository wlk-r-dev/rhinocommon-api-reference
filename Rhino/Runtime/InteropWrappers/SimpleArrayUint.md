# SimpleArrayUint

SimpleArrayUint
SimpleArrayUint class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayUint()
Initializes a new <b>SimpleArrayInt</b> class.
SimpleArrayUint(IEnumerable<uint> values)
Initializes a new <b>SimpleArrayInt</b> class.

## Properties (2)

Count
Gets the number of elements in this array.
UnsignedCount
Gets the number of elements in this array.

## Methods (4)

ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
