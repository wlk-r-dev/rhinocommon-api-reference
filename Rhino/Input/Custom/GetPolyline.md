# GetPolyline

GetPolyline
GetPolyline class
Use to interactively get a polyline.

### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (1)

GetPolyline()

## Properties (6)

FirstPointPrompt
Prompt when getting first point
FourthPointPrompt
Prompt when getting fourth point
MaxPointCount
MinPointCount
SecondPointPrompt
Prompt when getting second point
ThirdPointPrompt
Prompt when getting third point

## Methods (4)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Get(Polyline polyline)
Perform the 'get' operation.
SetFirstPoint(Point3d point)
Use SetFirstPoint to specify the line's starting point and skip the start point interactive picking
