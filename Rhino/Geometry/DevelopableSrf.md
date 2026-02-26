# DevelopableSrf

DevelopableSrf
DevelopableSrf class
Helpers for developable surface functions

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

DevelopableSrf()
Initializes a new instance of the DevelopableSrf class

## Methods (4)

GetLocalDevopableRuling(NurbsCurve rail0,Double t0, Interval dom0, NurbsCurve rail1,Double t1, Interval dom1,Double t0_out,Double t1_out)
Finds minimum twist ruling between 2 curves at local domains
RulingMinTwist(NurbsCurve rail0,Double t0, Interval dom0, NurbsCurve rail1,Double t1, Interval dom1,Double t0_out,Double t1_out,Double cos_twist_out)
Find a ruling from rail0(t0_out) to rail1(t1_out) that has the least twist across the ruling with t0_out in domain0 and t1_out in domain1. max_cos_twist is cos(twist) for the returned ruling
RulingMinTwist(NurbsCurve rail0,Double t0, NurbsCurve rail1,Double t1, Interval dom1,Double t1_out,Double cos_twist_out)
Find a ruling from rail0(t0) to rail1(t1_out) that has the least twist across the ruling with t1_out in domain1. max_cos_twist is cos(twist) for the returned ruling
UntwistRulings(NurbsCurve rail0, NurbsCurve rail1, ref IEnumerable<Point2d> rulings)
