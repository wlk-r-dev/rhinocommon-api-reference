# SimpleArray2dex

SimpleArray2dex
SimpleArray2dex class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArray2dex()
Initializes a new <b>SimpleArray2dex</b> class.
SimpleArray2dex(IEnumerable<IndexPair> values)
Initializes a new <b>SimpleArray2dex</b> class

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
