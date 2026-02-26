# DistancingMode

DistancingMode
DistancingMode enum
Defines how offset and similar operations should work.

### Derived Classes:

Namespace: Rhino.Geometry
Available since: 6.0
Values (5)
Undefined = 0
Nothing is defined. This serves as null.
Linear = 1
When geometrically possible, offsets with a linear distance.
LinearFromEnd = 2
When geometrically possible and an opposite side exists, offsets with a linear distance from that side.
Ratio = 3
When geometrically possible, uses a percentage of respective neighbours to compute offsets.
RatioFromEnd = 4
When geometrically possible and an opposite side exists, uses a percentage of respective neighbours to compute offsets.
