# ZBufferCapture

ZBufferCapture
ZBufferCapture class
Provides functionality for getting the z-buffer values from a viewport and a given display mode

### Derived Classes:

Namespace: Rhino.Display

## Constructors (1)

ZBufferCapture(RhinoViewport viewport)

## Methods (16)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
GrayscaleDib()
HitCount()
MaxZ()
MinZ()
SetDisplayMode(Guid modeId)
ShowAnnotations(Boolean on)
ShowCurves(Boolean on)
ShowIsocurves(Boolean on)
ShowLights(Boolean on)
ShowMeshWires(Boolean on)
ShowPoints(Boolean on)
ShowText(Boolean on)
WorldPointAt(Int32 x,Int32 y)
ZValueAt(Int32 x,Int32 y)
