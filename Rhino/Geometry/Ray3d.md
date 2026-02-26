# Ray3d

Ray3d
Ray3d struct
Represents an immutable ray in three dimensions, using position and direction.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

Ray3d(Point3d position, Vector3d direction)
Initializes a new Ray3d instance.

## Properties (2)

Direction
Gets the direction vector of this ray.
Position
Gets the starting position of this ray.

## Methods (5)

EpsilonEquals(Ray3d other,Double epsilon)
Check that all values in other are within epsilon of the values in this
Equals(Ray3d ray)
Determines whether the specified Ray3d has the same value as the present ray.
Equals(Object obj)
Determines whether the specified System.Object is a Ray3d and has the same values as the present ray.
GetHashCode()
Computes a hashing number that represents the current ray.
PointAt(Double t)
Evaluates a point along the ray.

## Operators (2)

!=
Determines whether two <b>Ray3d</b> have different values.
==
Determines whether two <b>Ray3d</b> have equal values.
