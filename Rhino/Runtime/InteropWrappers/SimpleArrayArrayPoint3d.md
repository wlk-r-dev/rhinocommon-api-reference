# SimpleArrayArrayPoint3d

SimpleArrayArrayPoint3d
SimpleArrayArrayPoint3d class
Wrapper for ON_SimpleArray, ON_SimpleArray If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

SimpleArrayArrayPoint3d()
Initializes a new empty <b>SimpleArrayArrayPoint3d</b> instance.

## Properties (2)

Count
Gets the amount of polylines in this array.
Item
Gets a point in a polyline.

## Methods (6)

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
PointCountAt(Int32 index)
Gets the amount of points in a polyline.
PolylineAt(Int32 index)
Gets a polyline at an index.
