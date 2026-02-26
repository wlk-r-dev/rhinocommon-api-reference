# SimpleArrayInt

SimpleArrayInt
SimpleArrayInt class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayInt()
Initializes a new <b>SimpleArrayInt</b> class.
SimpleArrayInt(IEnumerable<int> values)
Initializes a new <b>SimpleArrayInt</b> class

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (4)

ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
