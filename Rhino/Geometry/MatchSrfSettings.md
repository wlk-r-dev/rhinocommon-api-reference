# MatchSrfSettings

MatchSrfSettings
MatchSrfSettings class
Settings for matching a surface edge to other edge(s)

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

MatchSrfSettings(Continuity match, Continuity otherEnd)
Constructor

## Properties (11)

Average
If true, change both surfaces
Continuity
Match the shape of the edge being edited to the target edge <b>Continuity.C0_continuous</b> : edge position only <b>Continuity.G1_continuous</b> : edge position and tangency <b>Continuity.G2_continuous</b> : edge position, tangency and curvature
MatchClosestPoints
Match the edge to the closest points on the target edge
OtherEnd
Maintain the shape of the edge opposite the one being edited <b>Continuity.None</b> : opposite edge is free to change <b>Continuity.C0_continuous</b> : opposite edge position only <b>Continuity.G1_continuous</b> : opposite edge position and tangency <b>Continuity.G2_continuous</b> : opposite edge position, tangency and curvature
PreserveIso
The way the surface iso-lines align with the target
RefineAngleToleranceRadians
Angle between surface normals during refinement
RefineCurvatureTolerance
Percentage radius of curvature difference during refinement
RefineMatch
Add control point rows to the surface if necessary
RefinePositionalTolerance
Absolute distance tolerance for refinement
ReverseAverageTargetDirection
Reverse the direction of the target for the averaged edge.
ReverseMatchDirection
Reverse the direction of the edge to match.

## Methods (1)

EnableRefinement(Boolean enabled,Double positionalTolerance,Double angleToleranceRadians,Double curvatureTolerance)
Enable refinement of the surface being edited
