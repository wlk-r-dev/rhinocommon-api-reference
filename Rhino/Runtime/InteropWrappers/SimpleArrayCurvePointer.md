# SimpleArrayCurvePointer

SimpleArrayCurvePointer
SimpleArrayCurvePointer class
Wrapper for a C++ ON_SimpleArray of ON_Curve* or constant ON_Curve*. If you are not writing C++ code, then you can ignore this class.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayCurvePointer()
Initializes a new <b>SimpleArrayCurvePointer</b> instance.
SimpleArrayCurvePointer(IEnumerable<Curve> curves)
Initializes a new <b>SimpleArrayCurvePointer</b> instance, from a set of input curves.

## Methods (5)

ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToNonConstArray()
Copies the unmanaged array to a managed counterpart.
