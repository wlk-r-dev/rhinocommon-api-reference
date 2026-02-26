# SimpleArrayExtrusionPointer

SimpleArrayExtrusionPointer
SimpleArrayExtrusionPointer class
Wrapper for a C++ ON_SimpleArray or ON_SimpleArray If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

SimpleArrayExtrusionPointer()
Initializes a new <b>SimpleArrayExtrusionPointer</b> instance.

## Properties (1)

Count
Gets the amount of Extrusions in this array.

## Methods (6)

Add(Extrusion extrusion,Boolean asConst)
Adds a extrusion to the list.
ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToNonConstArray()
Copies the unmanaged array to a managed counterpart.
