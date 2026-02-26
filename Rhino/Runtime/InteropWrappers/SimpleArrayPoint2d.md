# SimpleArrayPoint2d

SimpleArrayPoint2d
SimpleArrayPoint2d class
ON_SimpleArray class wrapper. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

SimpleArrayPoint2d()
Initializes a new empty <b>SimpleArrayPoint3d</b> instance.

## Properties (1)

Count
Gets the amount of points in this array.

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
ToArray()
Copies the unmanaged array to a managed counterpart.
