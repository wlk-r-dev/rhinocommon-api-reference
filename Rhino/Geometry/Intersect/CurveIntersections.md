# CurveIntersections

CurveIntersections
CurveIntersections class
Maintains an ordered list of Curve Intersection results.

### Derived Classes:

Namespace: Rhino.Geometry.Intersect

## Constructors (1)

CurveIntersections()
Initializes a new instance of the CurveIntersections class

## Properties (2)

Count
Gets the number of recorded intersection events.
Item
Gets the intersection event data at the given index.

## Methods (4)

CopyTo(IntersectionEvent[] array,Int32 arrayIndex)
Copies all intersection results into another array, departing at an index in the target array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
GetEnumerator()
Returns an enumerator that is capable of yielding all IntersectionEvents in the collection.
