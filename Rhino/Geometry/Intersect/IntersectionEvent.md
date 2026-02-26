# IntersectionEvent

IntersectionEvent
IntersectionEvent class
Provides all the information for a single Curve Intersection event.

### Derived Classes:

Namespace: Rhino.Geometry.Intersect

## Constructors (1)

IntersectionEvent()
Initializes a new instance of the IntersectionEvent class

## Properties (10)

IsOverlap
All curve intersection events are either a single point or an overlap.
IsPoint
All curve intersection events are either a single point or an overlap.
OverlapA
Gets the interval on curve A where the overlap occurs. If the intersection type is not overlap, this value is meaningless.
OverlapB
Gets the interval on curve B where the overlap occurs. If the intersection type is not overlap, this value is meaningless.
ParameterA
Gets the parameter on Curve A where the intersection occurred. If the intersection type is overlap, then this will return the start of the overlap region.
ParameterB
Gets the parameter on Curve B where the intersection occurred. If the intersection type is overlap, then this will return the start of the overlap region.
PointA
Gets the point on Curve A where the intersection occurred. If the intersection type is overlap, then this will return the start of the overlap region.
PointA2
Gets the end point of the overlap on Curve A. If the intersection type is not overlap, this value is meaningless.
PointB
Gets the point on Curve B (or Surface B) where the intersection occurred. If the intersection type is overlap, then this will return the start of the overlap region.
PointB2
Gets the end point of the overlap on Curve B (or Surface B). If the intersection type is not overlap, this value is meaningless.

## Methods (4)

CompareEquivalent(IntersectionEvent eventA, IntersectionEvent eventB,Double relativePointTolerance,TextLog log)
Compare intersection events.
CompareEquivalent(IntersectionEvent eventA, IntersectionEvent eventB,Double relativePointTolerance)
Compare intersection events.
SurfaceOverlapParameter(out Interval uDomain, out Interval vDomain)
If this instance records a Curve|Surface intersection event, andthe intersection type ifoverlap, then use this function to get the U and V domains on the surface where the overlap occurs.
SurfacePointParameter(Double u,Double v)
If this instance records a Curve|Surface intersection event, andthe intersection type ispoint, then use this function to get the U and V parameters on the surface where the intersection occurs.
