# HiddenLineDrawing

HiddenLineDrawing
HiddenLineDrawing class
Represents a hidden line drawing object. A hidden line drawing consists of curves generated from source objects. The curves correspond to edges, and silhouettes of source objects and intersections with cutting planes.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

HiddenLineDrawing()
Initializes a new instance of the HiddenLineDrawing class

## Properties (4)

Points
Point objects calculated by the hidden line drawing.
Segments
Sub-curve objects calculated by the hidden line drawing.
Viewport
Returns the ViewportInfo used by the hidden line drawing.
WorldToHiddenLine
Returns the world-coordinate system to HLD-coordinate system transformation.

## Methods (5)

BoundingBox(Boolean includeHidden)
Get tight bounding box of the hidden line drawing.
Compute(HiddenLineDrawingParameters parameters,Boolean multipleThreads, IProgress<double> progress,CancellationToken cancelToken)
Perform the hidden line drawing calculation based on input parameters
Compute(HiddenLineDrawingParameters parameters,Boolean multipleThreads)
Perform the hidden line drawing calculation based on input parameters
Dispose()
Actively reclaims unmanaged resources that this instance uses.
RejoinCompatibleVisible()
Join consecutive visible curves from a single FullCurve
