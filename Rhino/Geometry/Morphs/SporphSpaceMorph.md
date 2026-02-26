# SporphSpaceMorph

SporphSpaceMorph
SporphSpaceMorph class
Deforms an object from a source surface to a target surface.
**Inheritence: Rhino.Geometry.SpaceMorph→SporphSpaceMorph**


### Derived Classes:

Namespace: Rhino.Geometry.Morphs

## Constructors (3)

SpaceMorph()
Initializes a new instance of the SpaceMorph class
SporphSpaceMorph(Surface surface0, Surface surface1, Point2d surface0Param, Point2d surface1Param)
Constructs a Sporph space morph.
SporphSpaceMorph(Surface surface0, Surface surface1)
Constructs a Sporph space morph.

## Properties (5)

ConstrainNormal
Specifies how the normal direction of the base surface is mapped onto the target surface. To use the target surface normal, set to <b>Vector3d.Unset</b> .
IsValid
Returns True if the space morph definition is valid, False otherwise.
PreserveStructure
True if the morph should be done in a way that preserves the structure of the geometry. In particular, for NURBS objects, True means that only the control points are moved. The PreserveStructure value does not affect the way meshes and points are morphed. The default is false.
QuickPreview
True if the morph should be done as quickly as possible because the result is being used for some type of dynamic preview. If QuickPreview is true, the tolerance may be ignored. The QuickPreview value does not affect the way meshes and points are morphed. The default is false.
Tolerance
The desired accuracy of the morph. This value is primarily used for deforming surfaces and breps. The default is 0.0 and any value <= 0.0 is ignored by morphing functions. The Tolerance value does not affect the way meshes and points are morphed.

## Methods (7)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
IsMorphable(GeometryBase geometry)
True if the geometry can be morphed by calling SpaceMorph.Morph(geometry)
Morph(GeometryBase geometry)
Apply the space morph to geometry.
Morph(ref Plane plane)
Apply the space morph to a plane.
MorphPoint(Point3d point)
Morphs an Euclidean point.
MorphPoint(Point3d point)
Morphs an Euclidean point.
This method is abstract.
