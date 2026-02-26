# PolyCurve

PolyCurve
PolyCurve class
Represents a curve that is the result of joining several (possibly different) types of curves.
**Inheritence: Rhino.Runtime.CommonObject→Rhino.Geometry.GeometryBase→Rhino.Geometry.Curve→PolyCurve**


### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (6)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
Curve(SerializationInfo info, StreamingContext context)
Protected serialization constructor for internal use.
GeometryBase(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
PolyCurve()
Initializes a new, empty polycurve.
PolyCurve(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.

## Properties (28)

Degree
Gets the maximum algebraic degree of any span or a good estimate if curve spans are not algebraic.
Dimension
Gets the dimension of the object.
The dimension is typically three. For parameter space trimming curves the dimension is two. In rare cases the dimension can be one or greater than three.
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
Domain
Gets or sets the domain of the curve.
HasBrepForm
Returns True if the Brep.TryConvertBrep function will be successful for this object
HasGap
This is a quick way to see if the curve has gaps between the sub curve segments.
HasUserData
Gets True if this class has any custom information attached to it through UserData.
IsClosed
Gets a value indicating whether or not this curve is a closed curve.
IsDeformable
True if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsNested
Gets a value indicating whether or not a PolyCurve contains nested PolyCurves.
IsPeriodic
Gets a value indicating whether or not this curve is considered to be Periodic.
IsShallowDuplicate
Is this instance a 'shallow copy'. Shallow copies are no different than regular instances with the exception that they will convert to complete independent 'deep' copies if a non const operation is perform on the instance (something that mutates the internal data)
IsSubDFriendly
Returns True if the curve is a cubic, non-rational, uniform NURBS curve that is either periodic or has natural end conditions. Otherwise, False is returned.
IsValid
Tests an object to see if it is valid.
ObjectType
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
PointAtEnd
Evaluates point at the end of the curve.
PointAtMid
Evaluates point at the middle, or mid, of the curve.
PointAtStart
Evaluates point at the start of the curve.
SegmentCount
Gets the number of segments that make up this Polycurve.
SpanCount
Gets the number of non-empty smooth (c-infinity) spans in the curve.
TangentAtEnd
Evaluate unit tangent vector at the end of the curve.
TangentAtStart
Evaluates the unit tangent vector at the start of the curve.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount
Gets the amount of user strings.

## Methods (289)

Append(Arc arc)
Appends and matches the start of the arc to the end of polycurve. This function will fail if the polycurve is closed or if SegmentCount > 0 and the arc is closed.
Append(Curve curve)
Appends and matches the start of the curve to the end of polycurve. This function will fail if the PolyCurve is closed or if SegmentCount > 0 and the new segment is closed.
Append(Line line)
Appends and matches the start of the line to the end of polycurve. This function will fail if the polycurve is closed.
AppendSegment(Curve curve)
Appends the curve to the polycurve without changing the new segment's geometry. This function will fail if the PolyCurve is closed or if SegmentCount > 0 and the new segment is closed.
ChangeClosedCurveSeam(Double t)
If this curve is closed, then modify it so that the start/end point is at curve parameter t.
ChangeDimension(Int32 desiredDimension)
Changes the dimension of a curve.
CleanUp()
Removes any nesting of polycurves. If this polycurve has just a single segment, the segment is returned. If, after nest removal, there are adjacent segments which are polylines, they are combined into a single polyline. The new curve may have a different domain from this polycurve. If the start and end segments of a closed input are polylines, the result may have a different seam location since the start and end segments will be combined.
ClosedCurveOrientation()
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in the world XY plane. Only works with simple (no self intersections) closed, planar curves.
ClosedCurveOrientation(Plane plane)
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.
ClosedCurveOrientation(Transform xform)
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve. Only works with simple (no self intersections) closed, planar curves.
ClosedCurveOrientation(Vector3d upDirection)
Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.
ClosestPoint(Point3d testPoint,Double t,Double maximumDistance)
Finds the parameter of the point on a curve that is closest to testPoint. If the maximumDistance parameter is > 0, then only points whose distance to the given point is <= maximumDistance will be returned. Using a positive value of maximumDistance can substantially speed up the search.
ClosestPoint(Point3d testPoint,Double t)
Finds parameter of the point on a curve that is closest to testPoint. If the maximumDistance parameter is > 0, then only points whose distance to the given point is <= maximumDistance will be returned. Using a positive value of maximumDistance can substantially speed up the search.
ClosestPoints(Curve otherCurve, out Point3d pointOnThisCurve, out Point3d pointOnOtherCurve)
Gets closest points between this and another curves.
ClosestPoints(IEnumerable<GeometryBase> geometry, out Point3d pointOnCurve, out Point3d pointOnObject,Int32 whichGeometry,Double maximumDistance)
Finds the object (and the closest point in that object) that is closest to this curve.
Breps, surfaces, curves and point clouds are examples of objects that can be passed to this function.
ClosestPoints(IEnumerable<GeometryBase> geometry, out Point3d pointOnCurve, out Point3d pointOnObject,Int32 whichGeometry)
Finds the object (and the closest point in that object) that is closest to this curve.
Breps, surfaces, curves and point clouds are examples of objects that can be passed to this function.
CombineShortSegments(Double tolerance)
Looks for segments that are shorter than tolerance that can be combined. For NURBS of degree greater than 1, spans are combined by removing knots. Similarly for NURBS segments of polycurves. Otherwise, RemoveShortSegments() is called. Does not change the domain, but it will change the relative parameterization.
ComponentIndex()
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
Contains(Point3d testPoint, Plane plane,Double tolerance)
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset.
Contains(Point3d testPoint, Plane plane)
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset.
Contains(Point3d testPoint)
Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset. Both curve and point are projected to the World XY plane.
ControlPolygon()
Gets the curve's control polygon.
CreateArcBlend(Point3d startPt, Vector3d startDir, Point3d endPt, Vector3d endDir,Double controlPointLengthRatio)
Creates a polycurve consisting of two tangent arc segments that connect two points and two directions.
CreateArcCornerRectangle(Rectangle3d rectangle,Double radius)
Creates an arc-cornered (rounded) rectangular curve.
CreateArcLineArcBlend(Point3d startPt, Vector3d startDir, Point3d endPt, Vector3d endDir,Double radius)
Creates an arc-line-arc blend curve between two curves. The output is generally a PolyCurve with three segments: arc, line, arc. In some cases, one or more of those segments will be absent because they would have 0 length. If there is only a single segment, the result will either be an ArcCurve or a LineCurve.
CreateBlendCurve(Curve curve0,Double t0,Boolean reverse0, BlendContinuity continuity0, Curve curve1,Double t1,Boolean reverse1, BlendContinuity continuity1)
Makes a curve blend between 2 curves at the parameters specified with the directions and continuities specified
CreateBlendCurve(Curve curveA, Curve curveB, BlendContinuity continuity,Double bulgeA,Double bulgeB)
Create a Blend curve between two existing curves.
CreateBlendCurve(Curve curveA, Curve curveB, BlendContinuity continuity)
Create a Blend curve between two existing curves.
CreateBooleanDifference(Curve curveA, Curve curveB,Double tolerance)
Calculates the boolean difference between two closed, planar curves. Note, curves must be co-planar.
CreateBooleanDifference(Curve curveA, Curve curveB)
Calculates the boolean difference between two closed, planar curves. Note, curves must be co-planar.
CreateBooleanDifference(Curve curveA, IEnumerable<Curve> subtractors,Double tolerance)
Calculates the boolean difference between a closed planar curve, and a list of closed planar curves. Note, curves must be co-planar.
CreateBooleanDifference(Curve curveA, IEnumerable<Curve> subtractors)
Calculates the boolean difference between a closed planar curve, and a list of closed planar curves. Note, curves must be co-planar.
CreateBooleanIntersection(Curve curveA, Curve curveB,Double tolerance)
Calculates the boolean intersection of two closed, planar curves. Note, curves must be co-planar.
CreateBooleanIntersection(Curve curveA, Curve curveB)
Calculates the boolean intersection of two closed, planar curves. Note, curves must be co-planar.
CreateBooleanRegions(IEnumerable<Curve> curves, Plane plane, IEnumerable<Point3d> points,Boolean combineRegions,Double tolerance)
Curve Boolean method, which trims and splits curves based on their overlapping regions.
CreateBooleanRegions(IEnumerable<Curve> curves, Plane plane,Boolean combineRegions,Double tolerance)
Calculates curve Boolean regions, which trims and splits curves based on their overlapping regions.
CreateBooleanUnion(IEnumerable<Curve> curves,Double tolerance)
Calculates the boolean union of two or more closed, planar curves. Note, curves must be co-planar.
CreateBooleanUnion(IEnumerable<Curve> curves)
Calculates the boolean union of two or more closed, planar curves. Note, curves must be co-planar.
CreateConicCornerRectangle(Rectangle3d rectangle,Double rho)
Creates a conic-corned (rounded) rectangular curve.
CreateControlPointCurve(IEnumerable<Point3d> points,Int32 degree)
Constructs a curve from a set of control-point locations.
CreateControlPointCurve(IEnumerable<Point3d> points)
Constructs a control-point of degree=3 (or less).
CreateCurve2View(Curve curveA, Curve curveB, Vector3d vectorA, Vector3d vectorB,Double tolerance,Double angleTolerance)
Creates a third curve from two curves that are planar in different construction planes. The new curve looks the same as each of the original curves when viewed in each plane.
CreateFillet(Curve curve0, Curve curve1,Double radius,Double t0Base,Double t1Base)
Computes the fillet arc for a curve filleting operation.
CreateFilletCornersCurve(Curve curve,Double radius,Double tolerance,Double angleTolerance)
Rounds the corners of a kinked curve with arcs of a single, specified radius.
CreateFilletCurves(Curve curve0, Point3d point0, Curve curve1, Point3d point1,Double radius,Boolean join,Boolean trim,Boolean arcExtension,Double tolerance,Double angleTolerance)
Creates a tangent arc between two curves and trims or extends the curves to the arc.
CreateInterpolatedCurve(IEnumerable<Point3d> points,Int32 degree, CurveKnotStyle knots, Vector3d startTangent, Vector3d endTangent)
Interpolates a sequence of points. Used by InterpCurve Command This routine works best when degree=3.
CreateInterpolatedCurve(IEnumerable<Point3d> points,Int32 degree, CurveKnotStyle knots)
Interpolates a sequence of points. Used by InterpCurve Command This routine works best when degree=3.
CreateInterpolatedCurve(IEnumerable<Point3d> points,Int32 degree)
Interpolates a sequence of points. Used by InterpCurve Command This routine works best when degree=3.
CreateMatchCurve(Curve curve0,Boolean reverse0, BlendContinuity continuity, Curve curve1,Boolean reverse1, PreserveEnd preserve,Boolean average)
Changes a curve end to meet a specified curve with a specified continuity.
CreateMeanCurve(Curve curveA, Curve curveB,Double angleToleranceRadians)
Constructs a mean, or average, curve from two curves.
CreateMeanCurve(Curve curveA, Curve curveB)
Constructs a mean, or average, curve from two curves.
CreatePeriodicCurve(Curve curve,Boolean smooth)
Removes kinks from a curve. Periodic curves deform smoothly without kinks.
CreatePeriodicCurve(Curve curve)
Removes kinks from a curve. Periodic curves deform smoothly without kinks.
CreateRevisionCloud(Curve curve,Int32 segmentCount,Double angle,Boolean flip)
Creates a revision cloud curve from a planar curve.
CreateRevisionCloud(IEnumerable<Point3d> points,Double angle,Boolean flip)
Creates a revision cloud curve from points that make up a planar polyline.
CreateSoftEditCurve(Curve curve,Double t, Vector3d delta,Double length,Boolean fixEnds)
Creates a soft edited curve from an existing curve using a smooth field of influence.
CreateTextOutlines(String text,String font,Double textHeight,Int32 textStyle,Boolean closeLoops, Plane plane,Double smallCapsScale,Double tolerance)
Creates outline curves created from a text string. The functionality is similar to what you find in Rhino's TextObject command or TextEntity.Explode() in RhinoCommon.
CreateTweenCurves(Curve curve0, Curve curve1,Int32 numCurves,Double tolerance)
Creates curves between two open or closed input curves. Uses the control points of the curves for finding tween curves. That means the first control point of first curve is matched to first control point of the second curve and so on. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CreateTweenCurves(Curve curve0, Curve curve1,Int32 numCurves)
Creates curves between two open or closed input curves. Uses the control points of the curves for finding tween curves. That means the first control point of first curve is matched to first control point of the second curve and so on. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CreateTweenCurvesWithMatching(Curve curve0, Curve curve1,Int32 numCurves,Double tolerance)
Creates curves between two open or closed input curves. Make the structure of input curves compatible if needed. Refits the input curves to have the same structure. The resulting curves are usually more complex than input unless input curves are compatible and no refit is needed. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CreateTweenCurvesWithMatching(Curve curve0, Curve curve1,Int32 numCurves)
Creates curves between two open or closed input curves. Make the structure of input curves compatible if needed. Refits the input curves to have the same structure. The resulting curves are usually more complex than input unless input curves are compatible and no refit is needed. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CreateTweenCurvesWithSampling(Curve curve0, Curve curve1,Int32 numCurves,Int32 numSamples,Double tolerance)
Creates curves between two open or closed input curves. Use sample points method to make curves compatible. This is how the algorithm works: Divides the two curves into an equal number of points, finds the midpoint between the corresponding points on the curves and interpolates the tween curve through those points. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CreateTweenCurvesWithSampling(Curve curve0, Curve curve1,Int32 numCurves,Int32 numSamples)
Creates curves between two open or closed input curves. Use sample points method to make curves compatible. This is how the algorithm works: Divides the two curves into an equal number of points, finds the midpoint between the corresponding points on the curves and interpolates the tween curve through those points. There is no matching of curves direction. Caller must match input curves direction before calling the function.
CurvatureAt(Double t)
Evaluate the curvature vector at a curve parameter.
DataCRC(UInt32 currentRemainder)
Returns a CRC calculated from the information that defines the object. This CRC can be used as a quick way to see if two objects are not identical.
DeleteAllUserStrings()
DeleteUserString(String key)
DerivativeAt(Double t,Int32 derivativeCount, CurveEvaluationSide side)
Evaluate the derivatives at the specified curve parameter.
DerivativeAt(Double t,Int32 derivativeCount)
Evaluate the derivatives at the specified curve parameter.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Dispose(Boolean disposing)
Overridden in order to destroy local display cache information
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
DivideAsContour(Point3d contourStart, Point3d contourEnd,Double interval)
Divides this curve at fixed steps along a defined contour line.
DivideByCount(Int32 segmentCount,Boolean includeEnds, out Point3d[] points)
Divide the curve into a number of equal-length segments.
DivideByCount(Int32 segmentCount,Boolean includeEnds)
Divide the curve into a number of equal-length segments.
DivideByLength(Double segmentLength,Boolean includeEnds, out Point3d[] points)
Divide the curve into specific length segments.
DivideByLength(Double segmentLength,Boolean includeEnds,Boolean reverse, out Point3d[] points)
Divide the curve into specific length segments.
DivideByLength(Double segmentLength,Boolean includeEnds,Boolean reverse)
Divide the curve into specific length segments.
DivideByLength(Double segmentLength,Boolean includeEnds)
Divide the curve into specific length segments.
DivideEquidistant(Double distance,Double[] curveParameters)
Calculates 3d points on a curve where the linear distance between the points is equal.
DivideEquidistant(Double distance)
Calculates 3d points on a curve where the linear distance between the points is equal.
DoDirectionsMatch(Curve curveA, Curve curveB)
Determines whether two curves travel more or less in the same direction.
Duplicate()
Duplicates this polycurve.
When not overridden in a derived class, this calls .
Duplicate()
Constructs a deep (full) copy of this object.
Duplicate()
Constructs an exact duplicate of this Curve.
DuplicateCurve()
Constructs an exact duplicate of this curve.
DuplicatePolyCurve()
Duplicates this polycurve.
This is the same as .
DuplicateSegments()
Duplicates curve segments. Explodes polylines, polycurves and G1 discontinuous NURBS curves. Single segment curves, such as lines, arcs, unkinked NURBS curves, are duplicated.
DuplicateShallow()
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
Explode()
Explodes this PolyCurve into a list of Curve segments. This willnot explodenested polycurves. Call <b>RemoveNesting</b> first if you need all individual segments.
Extend(CurveEnd side, CurveExtensionStyle style, IEnumerable<GeometryBase> geometry)
Extends a curve until it intersects a collection of objects.
Extend(CurveEnd side, CurveExtensionStyle style, Point3d endPoint)
Extends a curve to a point.
Extend(CurveEnd side,Double length, CurveExtensionStyle style)
Extends a curve by a specific length.
Extend(Interval domain)
Where possible, analytically extends curve to include the given domain. This will not work on closed curves. The original curve will be identical to the restriction of the resulting curve to the original curve domain.
Extend(Double t0,Double t1)
Where possible, analytically extends curve to include the given domain. This will not work on closed curves. The original curve will be identical to the restriction of the resulting curve to the original curve domain.
ExtendByArc(CurveEnd side, IEnumerable<GeometryBase> geometry)
Extends a curve by an Arc until it intersects a collection of objects.
ExtendByLine(CurveEnd side, IEnumerable<GeometryBase> geometry)
Extends a curve by a line until it intersects a collection of objects.
ExtendOnSurface(CurveEnd side, BrepFace face)
Extends a curve on a surface.
ExtendOnSurface(CurveEnd side, Surface surface)
Extends a curve on a surface.
ExtremeParameters(Vector3d direction)
Returns the parameter values of all local extrema. Parameter values are in increasing order so consecutive extrema define an interval on which each component of the curve is monotone. Note, non-periodic curves always return the end points.
Fair(Double distanceTolerance,Double angleTolerance,Int32 clampStart,Int32 clampEnd,Int32 iterations)
Fairs a curve object. Fair works best on degree 3 (cubic) curves. Attempts to remove large curvature variations while limiting the geometry changes to be no more than the specified tolerance.
FilletSurfaceToCurve(BrepFace face,Double t,Double u,Double v,Double radius,Int32 alignToCurve,Int32 railDegree,Int32 arcDegree, IEnumerable<double> arcSliders,Int32 numBezierSrfs,Double tolerance, List<Brep> out_fillets,Double[] fitResults)
Creates a constant-radius fillet surface between a surface and the curve.
FilletSurfaceToRail(BrepFace faceWithCurve, BrepFace secondFace,Double u1,Double v1,Int32 railDegree,Int32 arcDegree, IEnumerable<double> arcSliders,Int32 numBezierSrfs,Boolean extend, FilletSurfaceSplitType split_type,Double tolerance, List<Brep> out_fillets, List<Brep> out_breps0, List<Brep> out_breps1,Double[] fitResults)
Creates a surface between two surfaces, with a fixed rail curve on the first surface.
FindLocalInflection(Vector3d N, Interval subDomain,Double seed,Double curveParameter,Double angleError)
Local minimization for point on a curve with tangent perpendicular to N.
Fit(Int32 degree,Double fitTolerance,Double angleTolerance)
Fits a new curve through an existing curve.
FrameAt(Double t, out Plane plane)
Returns a 3d frame at a parameter.
FromBase64String(Int32 archive3dm,Int32 opennurbs,String base64Data)
Create a CommonObject instance from a Base64 encoded string. This is typically the values used when passing common objects around as JSON data
FromJSON(Dictionary<string, string> jsonDictionary)
Create a CommonObject instance from a JSON dictionary
FromJSON(String json)
Create a CommonObject instance from a JSON string
GeometryEquals(GeometryBase first, GeometryBase second)
Determines if two geometries equal one another, in pure geometrical shape. This version only compares the geometry itself and does not include any user data comparisons. This is a comparison by value: for two identical items it will be true, no matter where in memory they may be stored.
GeometryReferenceEquals(GeometryBase one, GeometryBase other)
Determines if two objects are respectively shallow copies, new managed instantiations of the same geometry, or similar internal references to the exact same geometry, both in managed and in unmanaged code.
GetBoundingBox(Plane plane, out Box worldBox)
Aligned Bounding box solver. Gets the plane aligned bounding box.
GetBoundingBox(Plane plane)
Aligned Bounding box solver. Gets the plane aligned bounding box.
GetBoundingBox(Boolean accurate)
Bounding box solver. Gets the world axis aligned bounding box for the geometry.
GetBoundingBox(Transform xform)
Aligned Bounding box solver. Gets the world axis aligned bounding box for the transformed geometry.
GetConicSectionType()
Returns the type of conic section based on the curve's shape.
GetConicSectionType(out Point3d focus1, out Point3d focus2, out Point3d center)
Returns the type of conic section based on the curve's shape.
GetCurveParameterFromNurbsFormParameter(Double nurbsParameter,Double curveParameter)
Convert a NURBS curve parameter to a curve parameter.
GetDistancesBetweenCurves(Curve curveA, Curve curveB,Double tolerance,Double maxDistance,Double maxDistanceParameterA,Double maxDistanceParameterB,Double minDistance,Double minDistanceParameterA,Double minDistanceParameterB)
Calculates the minimum and maximum distances between two curves. This function is useful for computing curve deviation. If you are not computing curve deviation, use <b>ClosestPoints(Curve, out Point3d, out Point3d)</b> .
GetFilletPoints(Curve curve0, Curve curve1,Double radius,Double t0Base,Double t1Base,Double t0,Double t1, out Plane filletPlane)
Finds points at which to cut a pair of curves so that a fillet of given radius can be inserted.
GetLength()
Gets the length of the curve with a fractional tolerance of 1.0e-8.
GetLength(Interval subdomain)
Get the length of a sub-section of the curve with a fractional tolerance of 1e-8.
GetLength(Double fractionalTolerance, Interval subdomain)
Get the length of a sub-section of the curve.
GetLength(Double fractionalTolerance)
Get the length of the curve.
GetLocalPerpPoint(Point3d testPoint,Double seedParmameter, Interval subDomain,Double curveParameter)
Search for a location on the curve, near seedParmameter, that is perpendicular to a test point.
GetLocalPerpPoint(Point3d testPoint,Double seedParmameter,Double curveParameter)
Search for a location on the curve, near seedParmameter, that is perpendicular to a test point.
GetLocalTangentPoint(Point3d testPoint,Double seedParmameter, Interval subDomain,Double curveParameter)
Search for a location on the curve, near seedParmameter, that is tangent to a test point.
GetLocalTangentPoint(Point3d testPoint,Double seedParmameter,Double curveParameter)
Search for a location on the curve, near seedParmameter, that is tangent to a test point.
GetNextDiscontinuity(Continuity continuityType,Double t0,Double t1,Double t)
Searches for a derivative, tangent, or curvature discontinuity.
GetNextDiscontinuity(Continuity continuityType,Double t0,Double t1,Double cosAngleTolerance,Double curvatureTolerance,Double t)
Searches for a derivative, tangent, or curvature discontinuity.
GetNurbsFormParameterFromCurveParameter(Double curveParameter,Double nurbsParameter)
Convert a curve parameter to a NURBS curve parameter.
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetPerpendicularFrames(IEnumerable<double> parameters)
Gets a collection of perpendicular frames along the curve. Perpendicular frames are also known as 'Zero-twisting frames' and they minimize rotation from one frame to the next.
GetSubCurves()
Gets subcurves from a curve. The results will be similar to what is produced by Rhino's Explode command.
GetUserString(String key)
Gets user string from this geometry.
GetUserStrings()
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
HasNurbsForm()
Does a NURBS curve representation of this curve exist?
InflectionPoints()
Returns a curve's inflection points. An inflection point is a location on a curve at which the sign of the curvature (i.e., the concavity) changes. The curvature at these locations is always 0.
InflectionPoints(Double[] curveParameters)
Returns a curve's inflection points. An inflection point is a location on a curve at which the sign of the curvature (i.e., the concavity) changes. The curvature at these locations is always 0.
IsArc()
Test a curve to see if it can be represented by an arc or circle within RhinoMath.ZeroTolerance.
IsArc(Double tolerance)
Test a curve to see if it can be represented by an arc or circle within the given tolerance.
IsCircle()
Test a curve to see if it can be represented by a circle within RhinoMath.ZeroTolerance.
IsCircle(Double tolerance)
Test a curve to see if it can be represented by a circle within the given tolerance.
IsClosable(Double tolerance,Double minimumAbsoluteSize,Double minimumRelativeSize)
Decide if it makes sense to close off this curve by moving the endpoint to the start based on start-end gap size and length of curve as approximated by chord defined by 6 points.
IsClosable(Double tolerance)
Decide if it makes sense to close off this curve by moving the endpoint to the start based on start-end gap size and length of curve as approximated by chord defined by 6 points.
IsContinuous(Continuity continuityType,Double t)
Test continuity at a curve parameter value.
IsEllipse()
Test a curve to see if it can be represented by an ellipse within RhinoMath.ZeroTolerance.
IsEllipse(Double tolerance)
Test a curve to see if it can be represented by an ellipse within a given tolerance.
IsInPlane(Plane testPlane,Double tolerance)
Test a curve to see if it lies in a specific plane.
IsInPlane(Plane testPlane)
Test a curve to see if it lies in a specific plane.
IsLinear()
Test a curve to see if it is linear to within RhinoMath.ZeroTolerance units (1e-12).
IsLinear(Double tolerance)
Test a curve to see if it is linear to within the custom tolerance.
IsPlanar()
Test a curve for planarity.
IsPlanar(Double tolerance)
Test a curve for planarity.
IsPolyline()
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
IsShort(Double tolerance, Interval subdomain)
Used to quickly find short curves.
IsShort(Double tolerance)
Used to quickly find short curves.
IsValidWithLog(String log)
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
JoinCurves(IEnumerable<Curve> inputCurves,Double joinTolerance,Boolean preserveDirection,Int32[] key)
Joins a collection of curve segments together.
JoinCurves(IEnumerable<Curve> inputCurves,Double joinTolerance,Boolean preserveDirection,Boolean simpleJoin,Int32[] key)
Joins a collection of curve segments together.
JoinCurves(IEnumerable<Curve> inputCurves,Double joinTolerance,Boolean preserveDirection)
Joins a collection of curve segments together.
JoinCurves(IEnumerable<Curve> inputCurves,Double joinTolerance)
Joins a collection of curve segments together.
JoinCurves(IEnumerable<Curve> inputCurves)
Joins a collection of curve segments together.
LcoalClosestPoint(Point3d testPoint,Double seed,Double t)
Find parameter of the point on a curve that is locally closest to the testPoint. The search for a local close point starts at a seed parameter.
LengthParameter(Double segmentLength,Double t, Interval subdomain)
Gets the parameter along the curve which coincides with a given length along the curve. A fractional tolerance of 1e-8 is used in this version of the function.
LengthParameter(Double segmentLength,Double t,Double fractionalTolerance, Interval subdomain)
Gets the parameter along the curve which coincides with a given length along the curve.
LengthParameter(Double segmentLength,Double t,Double fractionalTolerance)
Gets the parameter along the curve which coincides with a given length along the curve.
LengthParameter(Double segmentLength,Double t)
Gets the parameter along the curve which coincides with a given length along the curve. A fractional tolerance of 1e-8 is used in this version of the function.
LocalClosestPoint(Point3d testPoint,Double seed,Double t)
Find parameter of the point on a curve that is locally closest to the testPoint. The search for a local close point starts at a seed parameter.
MakeClosed(Double tolerance)
If IsClosed, just return true. Otherwise, decide if curve can be closed as follows: Linear curves polylinear curves with 2 segments, NURBS with 3 or less control points cannot be made closed. Also, if tolerance > 0 and the gap between start and end is larger than tolerance, curve cannot be made closed. Adjust the curve's endpoint to match its start point.
MakeDeformable()
If possible, converts the object into a form that can be accurately modified with "squishy" transformations like projections, shears, an non-uniform scaling.
MakeEndsMeet(Curve curveA,Boolean adjustStartCurveA, Curve curveB,Boolean adjustStartCurveB)
Makes adjustments to the ends of one or both input curves so that they meet at a point.
MaxCurvaturePoints()
Returns a curve's maximum curvature points. The maximum curvature points identify where the curvature starts to decrease in both directions from the points.
MaxCurvaturePoints(Double[] curveParameters)
Returns a curve's maximum curvature points. The maximum curvature points identify where the curvature starts to decrease in both directions from the points.
MemoryEstimate()
Computes an estimate of the number of bytes that this object is using in memory.
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
NonConstOperation()
Destroy cache handle
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
NormalizedLengthParameter(Double s,Double t, Interval subdomain)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
NormalizedLengthParameter(Double s,Double t,Double fractionalTolerance, Interval subdomain)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
NormalizedLengthParameter(Double s,Double t,Double fractionalTolerance)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
NormalizedLengthParameter(Double s,Double t)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
NormalizedLengthParameters(Double[] s,Double absoluteTolerance, Interval subdomain)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
NormalizedLengthParameters(Double[] s,Double absoluteTolerance,Double fractionalTolerance, Interval subdomain)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
NormalizedLengthParameters(Double[] s,Double absoluteTolerance,Double fractionalTolerance)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.
NormalizedLengthParameters(Double[] s,Double absoluteTolerance)
Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.
Offset(Plane plane,Double distance,Double tolerance, CurveOffsetCornerStyle cornerStyle)
Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the output array.
Offset(Point3d directionPoint, Vector3d normal,Double distance,Double tolerance, CurveOffsetCornerStyle cornerStyle)
Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the output array.
Offset(Point3d directionPoint, Vector3d normal,Double distance,Double tolerance,Double angleTolerance,Boolean loose, CurveOffsetCornerStyle cornerStyle, CurveOffsetEndStyle endStyle)
Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the output array.
OffsetNormalToSurface(Surface surface,Double height)
Finds a curve by offsetting an existing curve normal to a surface. The caller is responsible for ensuring that the curve lies on the input surface.
OffsetOnSurface(BrepFace face, Point2d throughPoint,Double fittingTolerance)
Offset a curve on a brep face surface. This curve must lie on the surface.
This overload allows to specify a surface point at which the offset will pass.
OffsetOnSurface(BrepFace face,Double distance,Double fittingTolerance)
Offset this curve on a brep face surface. This curve must lie on the surface.
OffsetOnSurface(BrepFace face,Double[] curveParameters,Double[] offsetDistances,Double fittingTolerance)
Offset a curve on a brep face surface. This curve must lie on the surface.
This overload allows to specify different offsets for different curve parameters.
OffsetOnSurface(Surface surface, Point2d throughPoint,Double fittingTolerance)
Offset a curve on a surface. This curve must lie on the surface.
This overload allows to specify a surface point at which the offset will pass.
OffsetOnSurface(Surface surface,Double distance,Double fittingTolerance)
Offset a curve on a surface. This curve must lie on the surface.
OffsetOnSurface(Surface surface,Double[] curveParameters,Double[] offsetDistances,Double fittingTolerance)
Offset this curve on a surface. This curve must lie on the surface.
This overload allows to specify different offsets for different curve parameters.
OffsetTangentToSurface(Surface surface,Double height)
Finds a curve by offsetting an existing curve tangent to a surface. The caller is responsible for ensuring that the curve lies on the input surface.
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
OnSwitchToNonConst()
Is called when a non-constant operation occurs.
PerpendicularFrameAt(Double t, out Plane plane)
Return a 3d frame at a parameter. This is slightly different than FrameAt in that the frame is computed in a way so there is minimal rotation from one frame to the next.
PlanarClosedCurveRelationship(Curve curveA, Curve curveB, Plane testPlane,Double tolerance)
Determines whether two coplanar simple closed curves are disjoint or intersect; otherwise, if the regions have a containment relationship, discovers which curve encloses the other.
PlanarCurveCollision(Curve curveA, Curve curveB, Plane testPlane,Double tolerance)
Determines if two coplanar curves collide (intersect).
PointAt(Double t)
Evaluates point at a curve parameter.
PointAtLength(Double length)
Gets a point at a certain length along the curve. The length must be non-negative and less than or equal to the length of the curve. Lengths will not be wrapped when the curve is closed or periodic.
PointAtNormalizedLength(Double length)
Gets a point at a certain normalized length along the curve. The length must be between or including 0.0 and 1.0, where 0.0 equals the start of the curve and 1.0 equals the end of the curve.
PolyCurveParameter(Int32 segmentIndex,Double segmentCurveParameter)
Converts a segment curve parameter to a polycurve parameter.
ProjectToBrep(Curve curve, Brep brep, Vector3d direction,Double tolerance)
Projects a Curve onto a Brep along a given direction.
ProjectToBrep(Curve curve, IEnumerable<Brep> breps, Vector3d direction,Double tolerance,Int32[] brepIndices)
Projects a Curve onto a collection of Breps along a given direction.
ProjectToBrep(Curve curve, IEnumerable<Brep> breps, Vector3d direction,Double tolerance)
Projects a Curve onto a collection of Breps along a given direction.
ProjectToBrep(IEnumerable<Curve> curves, IEnumerable<Brep> breps, Vector3d direction,Double tolerance,Int32[] curveIndices,Int32[] brepIndices)
Projects a collection of Curves onto a collection of Breps along a given direction.
ProjectToBrep(IEnumerable<Curve> curves, IEnumerable<Brep> breps, Vector3d direction,Double tolerance,Boolean loose,Int32[] curveIndices,Int32[] brepIndices)
Projects a collection of Curves onto a collection of Breps along a given direction.
ProjectToBrep(IEnumerable<Curve> curves, IEnumerable<Brep> breps, Vector3d direction,Double tolerance)
Projects a collection of Curves onto a collection of Breps along a given direction.
ProjectToMesh(Curve curve, IEnumerable<Mesh> meshes, Vector3d direction,Double tolerance)
Projects a curve to a set of meshes using a direction and tolerance.
ProjectToMesh(Curve curve, Mesh mesh, Vector3d direction,Double tolerance)
Projects a curve to a mesh using a direction and tolerance.
ProjectToMesh(IEnumerable<Curve> curves, IEnumerable<Mesh> meshes, Vector3d direction,Double tolerance,Boolean loose)
Projects a curve to a set of meshes using a direction and tolerance.
ProjectToMesh(IEnumerable<Curve> curves, IEnumerable<Mesh> meshes, Vector3d direction,Double tolerance)
Projects a curve to a set of meshes using a direction and tolerance.
ProjectToPlane(Curve curve, Plane plane)
Constructs a curve by projecting an existing curve to a plane.
PullToBrepFace(BrepFace face,Double tolerance)
Pulls this curve to a brep face and returns the result of that operation.
PullToBrepFace(Curve curve, BrepFace face,Double tolerance,Boolean loose)
Pull a curve to a BrepFace using closest point projection.
PullToBrepFace(Curve curve, BrepFace face,Double tolerance)
Pull a curve to a BrepFace using closest point projection.
PullToMesh(Mesh mesh,Double tolerance,Boolean loose)
Projects this curve onto a mesh.
PullToMesh(Mesh mesh,Double tolerance)
Makes a polyline approximation of the curve and gets the closest point on the mesh for each point on the curve. Then it "connects the points" so that you have a polyline on the mesh.
Rebuild(Int32 pointCount,Int32 degree,Boolean preserveTangents)
Rebuild a curve with a specific point count.
RemoveNesting()
Explodes nested polycurve segments and reconstructs this curve from the shattered remains. The result will have not have any PolyCurves as segments but it will have identical locus and parameterization.
RemoveShortSegments(Double tolerance)
Looks for segments that are shorter than tolerance that can be removed. Does not change the domain, but it will change the relative parameterization.
Repair(Double tolerance)
Repairs a curve.
Reparameterize()
Reparameterizes a curve using automatic parameterization.
Reverse()
Reverses the direction of the curve.
RibbonOffset(RibbonOffsetParameters ribbonParameters, out Curve[] railCurves, out Curve[] crossSectionCurves, out Brep[] brepSurfaces)
Ribbon offset method to mimic RibbonOffset command
RibbonOffset(Double distance,Double blendRadius, Point3d directionPoint, Vector3d normal,Double tolerance, out Curve[] crossSections, out Surface[] ruledSurfaces)
Offsets a closed curve in the following way: pProject the curve to a plane with given normal. Then, loose Offset the projection by distance + blend_radius and trim off self-intersection. THen, Offset the remaining curve back in the opposite direction by blend_radius, filling gaps with blends. Finally, use the elevations of the input curve to get the correct elevations of the result.
RibbonOffset(Double distance,Double blendRadius, Point3d directionPoint, Vector3d normal,Double tolerance,Double[] outputParameters,Double[] curveParameters)
Offsets a closed curve in the following way: pProject the curve to a plane with given normal. Then, loose Offset the projection by distance + blend_radius and trim off self-intersection. THen, Offset the remaining curve back in the opposite direction by blend_radius, filling gaps with blends. Finally, use the elevations of the input curve to get the correct elevations of the result.
RibbonOffset(Double distance,Double blendRadius, Point3d directionPoint, Vector3d normal,Double tolerance)
Offsets a closed curve in the following way: pProject the curve to a plane with given normal. Then, loose Offset the projection by distance + blend_radius and trim off self-intersection. THen, Offset the remaining curve back in the opposite direction by blend_radius, filling gaps with blends. Finally, use the elevations of the input curve to get the correct elevations of the result.
Rotate(Double angleRadians, Vector3d rotationAxis, Point3d rotationCenter)
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
Scale(Double scaleFactor)
Scales the object by the specified factor. The scale is centered at the origin.
SegmentCurve(Int32 index)
Gets the segment curve at the given index.
SegmentCurveParameter(Double polycurveParameter)
Converts a polycurve parameter to a segment curve parameter.
SegmentDomain(Int32 segmentIndex)
Returns the polycurve sub-domain assigned to a segment curve.
SegmentIndex(Double polycurveParameter)
Finds the segment used for evaluation at polycurve_parameter.
SegmentIndexes(Interval subdomain,Int32 segmentIndex0,Int32 segmentIndex1)
Finds the segments that overlap the Polycurve sub domain.
SetEndPoint(Point3d point)
Forces the curve to end at a specified point. Not all curve types support this operation.
SetStartPoint(Point3d point)
Forces the curve to start at a specified point. Not all curve types support this operation.
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
Simplify(CurveSimplifyOptions options,Double distanceTolerance,Double angleToleranceRadians)
Returns a geometrically equivalent PolyCurve.
The PolyCurve has the following properties
1. All the PolyCurve segments are LineCurve, PolylineCurve, ArcCurve, or NurbsCurve.
2. The NURBS Curves segments do not have fully multiple interior knots.
3. Rational NURBS curves do not have constant weights.
4. Any segment for which IsLinear() or IsArc() is True is a Line, Polyline segment, or an Arc.
5. Adjacent co-linear or co-circular segments are combined.
6. Segments that meet with G1-continuity have there ends tuned up so that they meet with G1-continuity to within machine precision.
SimplifyEnd(CurveEnd end, CurveSimplifyOptions options,Double distanceTolerance,Double angleToleranceRadians)
Same as SimplifyCurve, but simplifies only the last two segments at "side" end.
Smooth(Double smoothFactor,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem, Plane plane)
Smooths a curve by averaging the positions of control points in a specified region.
Smooth(Double smoothFactor,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem)
Smooths a curve by averaging the positions of control points in a specified region.
SpanDomain(Int32 spanIndex)
Get the domain of the curve span with the given index. Use the SpanCount property to test how many spans there are.
SpanVector()
Returns the vector of span division parameters for this curve.
Split(Brep cutter,Double tolerance,Double angleToleranceRadians)
Splits a curve into pieces using a polysurface.
Split(Brep cutter,Double tolerance)
Splits a curve into pieces using a polysurface.
Split(IEnumerable<double> t)
Splits (divides) the curve at a series of specified parameters. The parameter must be in the interior of the curve domain.
Split(Plane plane,Double tolerance,Double angleToleranceRadians)
Splits a curve into pieces using a surface.
Split(Surface cutter,Double tolerance,Double angleToleranceRadians)
Splits a curve into pieces using a surface.
Split(Surface cutter,Double tolerance)
Splits a curve into pieces using a surface.
Split(Double t)
Splits (divides) the curve at the specified parameter. The parameter must be in the interior of the curve's domain.
TangentAt(Double t)
Evaluates the unit tangent vector at a curve parameter.
ToArcsAndLines(Double tolerance,Double angleTolerance,Double minimumLength,Double maximumLength)
Converts a curve into polycurve consisting of arc segments. Sections of the input curves that are nearly straight are converted to straight-line segments.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
ToNurbsCurve()
Constructs a NURBS curve representation of this curve.
ToNurbsCurve(Interval subdomain)
Constructs a NURBS curve representation of this curve.
ToPolyline(Double tolerance,Double angleTolerance,Double minimumLength,Double maximumLength)
Gets a polyline approximation of a curve.
ToPolyline(Int32 mainSegmentCount,Int32 subSegmentCount,Double maxAngleRadians,Double maxChordLengthRatio,Double maxAspectRatio,Double tolerance,Double minEdgeLength,Double maxEdgeLength,Boolean keepStartPoint, Interval curveDomain)
Gets a polyline approximation of a curve.
ToPolyline(Int32 mainSegmentCount,Int32 subSegmentCount,Double maxAngleRadians,Double maxChordLengthRatio,Double maxAspectRatio,Double tolerance,Double minEdgeLength,Double maxEdgeLength,Boolean keepStartPoint)
Gets a polyline approximation of a curve.
TorsionAt(Double t)
Evaluate the torsion of a curve at a parameter. Sometimes also called the "second curvature", torsion is the rate of change of a curve's osculating plane.
Transform(Transform xform)
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
Translate(Double x,Double y,Double z)
Translates the object along the specified vector.
Translate(Vector3d translationVector)
Translates the object along the specified vector.
Trim(CurveEnd side,Double length)
Shortens a curve by a given length
Trim(Interval domain)
Removes portions of the curve outside the specified interval.
Trim(Double t0,Double t1)
Removes portions of the curve outside the specified interval.
TrimInterval(Interval domain)
Trims the curve in-place by removing portions of the curve outside the specified interval.
TrimInterval(Double t0,Double t1)
Trims the curve in-place by removing portions of the curve outside the specified interval.
TryGetArc(out Arc arc,Double tolerance)
Try to convert this curve into an Arc using a custom tolerance.
TryGetArc(out Arc arc)
Try to convert this curve into an Arc using RhinoMath.ZeroTolerance.
TryGetArc(Plane plane, out Arc arc,Double tolerance)
Try to convert this curve into an Arc using a custom tolerance.
TryGetArc(Plane plane, out Arc arc)
Try to convert this curve into an Arc using RhinoMath.ZeroTolerance.
TryGetCircle(out Circle circle,Double tolerance)
Try to convert this curve into a Circle using a custom tolerance.
TryGetCircle(out Circle circle)
Try to convert this curve into a circle using RhinoMath.ZeroTolerance.
TryGetEllipse(out Ellipse ellipse,Double tolerance)
Try to convert this curve into an Ellipse using a custom tolerance.
TryGetEllipse(out Ellipse ellipse)
Try to convert this curve into an Ellipse within RhinoMath.ZeroTolerance.
TryGetEllipse(Plane plane, out Ellipse ellipse,Double tolerance)
Try to convert this curve into an Ellipse using a custom tolerance.
TryGetEllipse(Plane plane, out Ellipse ellipse)
Try to convert this curve into an Ellipse within RhinoMath.ZeroTolerance.
TryGetPlane(out Plane plane,Double tolerance)
Test a curve for planarity and return the plane.
TryGetPlane(out Plane plane)
Test a curve for planarity and return the plane.
TryGetPolyline(out Polyline polyline,Double[] parameters)
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
TryGetPolyline(out Polyline polyline)
Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.
