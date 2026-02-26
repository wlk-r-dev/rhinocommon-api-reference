# SimpleArrayGuid

SimpleArrayGuid
SimpleArrayGuid class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayGuid()
Initializes a new <b>SimpleArrayGuid</b> class.
SimpleArrayGuid(IEnumerable<Guid> values)
Initializes a new <b>SimpleArrayGuid</b> class

## Properties (3)

Capacity
The capacity for the array
Count
Gets the amount of elements in this array.
Item
Get the Guid at index

## Methods (5)

Append(Guid uuid)
Appends a new <b>Guid</b> at the end of this array.
ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
