# SimpleArrayByte

SimpleArrayByte
SimpleArrayByte class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (4)

SimpleArrayByte()
Initializes a new <b>SimpleArrayByte</b> class.
SimpleArrayByte(IEnumerable<byte> values)
Initializes a new <b>SimpleArrayByte</b> class
SimpleArrayByte(int initialSize)
Initializes a new <b>SimpleArrayByte</b> class. Initial size of the array - all values are set to zero.
SimpleArrayByte(SimpleArrayByte other)
Initializes a new <b>SimpleArrayByte</b> with the contents of another SimpleArrayByte.

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (6)

Array()
Return the raw data.
ConstPointer()
Gets the constant (immutable) pointer of this array.
CopyTo(SimpleArrayByte other)
Copies the contents of a <b>SimpleArrayByte</b> into another SimpleArrayByte.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToArray()
Returns the managed counterpart of the unmanaged array.
