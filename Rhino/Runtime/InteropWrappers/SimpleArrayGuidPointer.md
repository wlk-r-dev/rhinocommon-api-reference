# SimpleArrayGuidPointer

SimpleArrayGuidPointer
SimpleArrayGuidPointer class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

SimpleArrayGuidPointer()
Initializes a new <b>SimpleArrayGuidPointer</b> class.

## Properties (2)

Count
Gets the amount of elements in this array.
Item
Get the Guid at index

## Methods (4)

ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
