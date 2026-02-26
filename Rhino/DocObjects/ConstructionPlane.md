# ConstructionPlane

ConstructionPlane
ConstructionPlane class
Represents a construction plane inside the document. Use Rhino.DocObjects.Tables.NamedConstructionPlaneTable methods and indexers to add and access a .

### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (1)

ConstructionPlane()
Initializes a new instance of <b>ConstructionPlane</b> .

## Properties (15)

DepthBuffered
Gets or sets whether the grid is drawn on top of geometry.
false=grid is always drawn behind 3d geometry
true=grid is drawn at its depth as a 3d plane and grid lines obscure things behind the grid.
GridLineCount
Gets or sets the total amount of grid lines in each direction.
GridSpacing
Gets or sets the distance between grid lines.
GridXColor
Gets or sets the color of the grid X-axis mark.
GridYColor
Gets or sets the color of the grid Y-axis mark.
GridZColor
Gets or sets the color of the grid Z-axis mark.
Name
Gets or sets the name of the construction plane.
Plane
Gets or sets the geometric plane to use for construction.
ShowAxes
Gets or sets whether the axes of the grid should be visible.
ShowGrid
Gets or sets whether the grid itself should be visible.
ShowZAxis
Gets or sets whether the Z axis of the grid should be visible.
SnapSpacing
when "grid snap" is enabled, the distance between snap points. Typically this is the same distance as grid spacing.
ThickLineColor
Gets or sets the color of the thicker, wider line.
ThickLineFrequency
Gets or sets the recurrence of a wider line on the grid.
0: No lines are thick, all are drawn thin.
1: All lines are thick.
2: Every other line is thick.
3: One line in three lines is thick (and two are thin).
4: ...
ThinLineColor
Gets or sets the color of the thinner, less prominent line.
