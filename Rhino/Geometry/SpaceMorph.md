# SpaceMorph

SpaceMorph
SpaceMorph class
Represents a spacial, Euclidean morph.
Derived Classes: BendSpaceMorph, FlowSpaceMorph, MaelstromSpaceMorph, SplopSpaceMorph, SporphSpaceMorph, StretchSpaceMorph, TaperSpaceMorph, TwistSpaceMorph
Namespace: Rhino.Geometry

## Constructors (1)

SpaceMorph()
Initializes a new instance of the SpaceMorph class

## Properties (3)

PreserveStructure
True if the morph should be done in a way that preserves the structure of the geometry. In particular, for NURBS objects, True means that only the control points are moved. The PreserveStructure value does not affect the way meshes and points are morphed. The default is false.
QuickPreview
True if the morph should be done as quickly as possible because the result is being used for some type of dynamic preview. If QuickPreview is true, the tolerance may be ignored. The QuickPreview value does not affect the way meshes and points are morphed. The default is false.
Tolerance
The desired accuracy of the morph. This value is primarily used for deforming surfaces and breps. The default is 0.0 and any value <= 0.0 is ignored by morphing functions. The Tolerance value does not affect the way meshes and points are morphed.

## Methods (4)

IsMorphable(GeometryBase geometry)
True if the geometry can be morphed by calling SpaceMorph.Morph(geometry)
Morph(GeometryBase geometry)
Apply the space morph to geometry.
Morph(ref Plane plane)
Apply the space morph to a plane.
MorphPoint(Point3d point)
Morphs an Euclidean point.
This method is abstract.
