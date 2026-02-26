# SimpleArrayPoint3d

SimpleArrayPoint3d
SimpleArrayPoint3d class
ON_SimpleArray, ON_3dPointArray, ON_PolyLine all have the same size This class wraps all of these C++ versions. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

SimpleArrayPoint3d()
Initializes a new empty <b>SimpleArrayPoint3d</b> instance.
SimpleArrayPoint3d(IEnumerable<Point3d> pts)
Initializes a new <b>SimpleArrayPoint3d</b> instance from a set of points

## Properties (1)

Count
Gets the amount of points in this array.

## Methods (6)

Add(Point3d pt)
Adds a point to the list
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
