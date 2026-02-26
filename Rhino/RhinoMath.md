# RhinoMath

Rhino
/
RhinoMath
RhinoMath class
Provides constants and static methods that are additional to System.Math .

### Derived Classes:

Namespace: Rhino

## Constructors (1)

RhinoMath()
Initializes a new instance of the RhinoMath class

## Methods (21)

Clamp(Double value,Double bound1,Double bound2)
Limits a <b>double</b> to be specified within an interval of two numbers, by specifying a fixed minimum and maximum.
Clamp(Int32 value,Int32 bound1,Int32 bound2)
Restricts a <b>int</b> to be specified within an interval of two integers.
CRC32(UInt32 currentRemainder,Byte[] buffer)
Advances the cyclic redundancy check value remainder given a byte array. http://en.wikipedia.org/wiki/Cyclic_redundancy_check.
CRC32(UInt32 currentRemainder,Double value)
Advances the cyclic redundancy check value remainder given a <b>double</b> . http://en.wikipedia.org/wiki/Cyclic_redundancy_check.
CRC32(UInt32 currentRemainder,Int32 value)
Advances the cyclic redundancy check value remainder given a <b>int</b> . http://en.wikipedia.org/wiki/Cyclic_redundancy_check.
EpsilonEquals(Double x,Double y,Double epsilon)
Compare two doubles for equality within some "epsilon" range
EpsilonEquals(Single x,Single y,Single epsilon)
Compare to floats for equality within some "epsilon" range
EvaluateNormal(Int32 limitDirection,Vector3d ds,Vector3d dt,Vector3d dss,Vector3d dst,Vector3d dtt,Vector3d n)
Expert tool to evaluate surface unit normal.
EvaluateNormalPartials(Vector3d ds,Vector3d dt,Vector3d dss,Vector3d dst,Vector3d dtt,Vector3d ns,Vector3d nt)
Expert tool to evaluate partial derivatives of surface unit normal.
EvaluateSectionalCurvature(Vector3d ds,Vector3d dt,Vector3d dss,Vector3d dst,Vector3d dtt,Vector3d planeNormal,Vector3d k)
Expert tool to evaluate sectional curvature from surface derivatives and section plane normal.
IntIndexToString(Int32 index)
Portrays an <b>int</b> index in text.
IsValidDouble(Double x)
Determines whether a <b>double</b> value is valid within the RhinoCommon context.
Rhino does not use Double.NaN by convention, so this test evaluates to True if:
x is not equal to RhinoMath.UnsetValue
System.Double.IsNaN(x) evaluates to false
System.Double.IsInfinity(x) evaluates to false
IsValidSingle(Single x)
Determines whether a <b>float</b> value is valid within the RhinoCommon context.
Rhino does not use Single.NaN by convention, so this test evaluates to True if:
x is not equal to RhinoMath.UnsetValue,
System.Single.IsNaN(x) evaluates to false
System.Single.IsInfinity(x) evaluates to false
MetersPerUnit(UnitSystem units)
Return number of meters per one unit of a given unit system
ParseNumber(String expression)
Evaluates command line math expression.
ToDegrees(Double radians)
Convert an angle from radians to degrees.
ToRadians(Double degrees)
Convert an angle from degrees to radians.
TryParseNumber(String expression,Double result)
Evaluates command line math expression.
UnitScale(UnitSystem from,Double fromMetersPerUnit, UnitSystem to,Double toMetersPerUnit)
Computes the scale factor for changing the measurements unit systems.
UnitScale(UnitSystem from, UnitSystem to)
Computes the scale factor for changing the measurements unit systems.
Wrap(Double value,Double bound1,Double bound2)
Limits a <b>double</b> to be specified within an interval of two numbers by repeating the available interval cyclically.

## Fields (12)

DefaultAngleTolerance
Represents the default angle tolerance, used when no other values are provided.
This is one degree, expressed in radians.
DefaultDistanceToleranceMillimeters
Get Rhino's default distance tolerance in millimeters.
Epsilon
Gets the value of DBL_EPSILON, which is the smallest positive floating point number x such that 1 + x != 1. This is different than Double.Epsilon which is the smallest positive Double value that is greater than zero.
HalfPI
Quarter of a rotation. 90 degrees. 1.57...
QuarterPI
One eigth of a rotation. 45 degrees. 0.78...
SqrtEpsilon
Represents a default value that is used when comparing square roots.
This value is several orders of magnitude larger than .
Tau
Ratio of circumference divided by radius. Full rotation. 360 degrees. 6.28...
TwoPI
Full rotation. 360 degrees. 6.28...
UnsetIntIndex
When signed int values are used in a context where 0 and small negative values are valid indices and there needs to be a value that indicates the index is not set.
UnsetSingle
Gets the single precision floating point number that is considered 'unset' in Rhino.
UnsetValue
Gets the Rhino standard Unset value. Use this value rather than Double.NaN when a bogus floating point value is required.
ZeroTolerance
Gets Rhino's Zero Tolerance constant, which is 2^-32. In cases when an absolute "zero" tolerance is required to compare model space coordinates, ZeroTolerance is used. The value of ZeroTolerance should be no smaller than <b>RhinoMath.Epsilon</b> and should be several orders of magnitude smaller than <b>RhinoMath.SqrtEpsilon</b> .
