# SimpleArrayGeometryPointer

SimpleArrayGeometryPointer
SimpleArrayGeometryPointer class
Wrapper for a C++ ON_SimpleArray* or ON_SimpleArray. If you are not writing C++ code, then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (3)

SimpleArrayGeometryPointer()
Initializes a new <b>SimpleArrayGeometryPointer</b> instance.
SimpleArrayGeometryPointer(IEnumerable geometry)
Expects all of the items in the IEnumerable to be GeometryBase types
SimpleArrayGeometryPointer(IEnumerable<GeometryBase> geometry)
Create an ON_SimpleArray<ON_Geometry*> filled with items in geometry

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
