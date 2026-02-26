# SimpleArrayBinaryArchiveReader

SimpleArrayBinaryArchiveReader
SimpleArrayBinaryArchiveReader class
Wrapper for ON_SimpleArray. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayBinaryArchiveReader()
Initializes a new <b>SimpleArrayBinaryArchiveReader</b> class.
SimpleArrayBinaryArchiveReader(IntPtr p)
Initializes a new <b>SimpleArrayBinaryArchiveReader</b> class.

## Properties (1)

Count
Gets the amount of elements in this array.

## Methods (5)

Add(BinaryArchiveReader reader)
Adds a new <b>BinaryArchiveReader</b> at the end of this array.
ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Get(Int32 index)
Get the BinaryArchiveReader at index.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
