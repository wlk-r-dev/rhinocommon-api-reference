# Point2f

Point2f
Point2f struct
Represents the two coordinates of a point in two-dimensional space, using Single -precision floating point numbers.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (2)

Point2f(double x, double y)
Initializes a new two-dimensional point from two double-precision floating point numbers as coordinates.
Coordinates will be internally converted to floating point numbers. This might cause precision loss.
Point2f(float x, float y)
Initializes a new two-dimensional point from two components.

## Properties (5)

IsValid
Gets a value indicating whether this point is considered valid.
Item
Accesses the coordinates of this point.
Unset
Gets the standard unset point.
X
Gets or sets the X (first) component of the vector.
Y
Gets or sets the Y (second) component of the vector.

## Methods (9)

CompareTo(Point2f other)
Compares this <b>Point2f</b> with another <b>Point2f</b> .
Coordinates evaluation priority is first X, then Y.
DistanceTo(Point2f other)
Computes the distance between two points.
DistanceToSquared(Point2f other)
Computes the squared distance between two points.
EpsilonEquals(Point2f other,Single epsilon)
Check that all values in other are within epsilon of the values in this
Equals(Point2f point)
Determines whether the specified <b>Point2f</b> has the same values as the present point.
Equals(Object obj)
Determines whether the specified System.Object is a <b>Point2f</b> and has the same values as the present point.
GetHashCode()
Computes a hash number that represents the current point.
ToString()
Constructs the string representation for the current point.
ToString(String format,IFormatProvider formatProvider)

## Operators (10)

-
Subtracts two <b>Point2f</b> s.
!=
Determines whether two <b>Point2f</b> have different values.
*
Multiplies a <b>Point2f</b> by a scalar.
/
Divides a <b>Point2f</b> by a scalar.
+
Sums two <b>Point2f</b> s.
<
Determines whether the first specified <b>Point2f</b> comes before (has inferior sorting value than) the second point.
Coordinates evaluation priority is first X, then Y.
<=
Determines whether the first specified <b>Point2f</b> comes before (has inferior sorting value than) the second point, or it is equal to it.
Coordinates evaluation priority is first X, then Y.
==
Determines whether two <b>Point2f</b> have equal values.
>
Determines whether the first specified <b>Point2f</b> comes after (has superior sorting value than) the second point.
Coordinates evaluation priority is first X, then Y.
>=
Determines whether the first specified <b>Point2f</b> comes after (has superior sorting value than) the second point, or it is equal to it.
Coordinates evaluation priority is first X, then Y.
