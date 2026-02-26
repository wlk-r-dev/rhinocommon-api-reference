# SimpleArrayFloat

SimpleArrayFloat
SimpleArrayFloat class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (4)

SimpleArrayFloat()
Initializes a new <b>SimpleArrayFloat</b> class.
SimpleArrayFloat(IEnumerable<float> values)
Initializes a new <b>SimpleArrayFloat</b> class
SimpleArrayFloat(int initialSize)
Initializes a new <b>SimpleArrayFloat</b> class. Initial size of the array - all values are set to zero.
SimpleArrayFloat(SimpleArrayFloat other)
Initializes a new <b>SimpleArrayFloat</b> with the contents of another SimpleArrayFloat.

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (6)

Array()
Return the raw data.
ConstPointer()
Gets the constant (immutable) pointer of this array.
CopyTo(SimpleArrayFloat other)
Copies the contents of a <b>SimpleArrayFloat</b> into another SimpleArrayFloat.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
