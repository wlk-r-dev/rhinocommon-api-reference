# Mesh

Mesh
Mesh class
Represents a geometry type that is defined by vertices and faces. This is often called a face-vertex mesh.
**Inheritence: Rhino.Runtime.CommonObject→Rhino.Geometry.GeometryBase→Mesh**


### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (5)

CommonObject()
Allows construction from inheriting classes.
CommonObject(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
GeometryBase(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.
Mesh()
Initializes a new empty mesh.
Mesh(SerializationInfo info, StreamingContext context)
Protected constructor for internal use.

## Properties (30)

ComponentStates
Gets access to the vertex hidden/visibility collection in this mesh. This is a runtime property and it is not saved in the 3dm file.
DisjointMeshCount
Gets the number of disjoint (topologically unconnected) pieces in this mesh.
Disposed
Indicates if this object has been disposed or the document it originally belonged to has been disposed.
FaceNormals
Gets access to the face normal collection in this mesh.
Faces
Gets access to the mesh face list.
HasBrepForm
Returns True if the Brep.TryConvertBrep function will be successful for this object
HasCachedTextureCoordinates
Will return True if SetCachedTextureCoordinates has been called; otherwise will return false.
HasPrincipalCurvatures
HasPrincipalCurvatures
HasUserData
Gets True if this class has any custom information attached to it through UserData.
IsClosed
Returns True if every mesh "edge" has two or more faces.
IsDeformable
True if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsDocumentControlled
If True this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
IsOriented
Returns True if the mesh is manifold and every pair of faces that share an "edge" have compatible orientations.
IsShallowDuplicate
Is this instance a 'shallow copy'. Shallow copies are no different than regular instances with the exception that they will convert to complete independent 'deep' copies if a non const operation is perform on the instance (something that mutates the internal data)
IsSolid
Returns True if the mesh is solid. A "solid" is a closed oriented manifold.
IsValid
Tests an object to see if it is valid.
Ngons
Gets access to the mesh ngon list.
Ngons represent groups of Faces (triangles + quads).
Faces are used to tessellate an Ngon internally.
When a triangle or quad is referenced in the Ngon list, it is no longer visualized and conceived as a single entity, but takes part of the Ngon.
If you need to get access to both Ngons and the faces that are not referenced by Ngons, that is, all polygons that are visible in the mesh, then use the helper method.
Normals
Gets access to the vertex normal collection in this mesh.
ObjectType
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
PartitionCount
Number of partition information chunks stored on this mesh based on the last call to CreatePartitions
PerformCorruptionTesting
Used to test ON_Object* pointers to see if they are a brep or mesh that is corrupt enough to crash Rhino.
TextureCoordinates
Gets access to the vertex texture coordinate collection in this mesh.
TopologyEdges
Gets the <b>Rhino.Geometry.Collections.MeshTopologyEdgeList</b> object associated with this mesh.
This object stores edge connectivity.
TopologyVertices
Gets the <b>Rhino.Geometry.Collections.MeshTopologyVertexList</b> object associated with this mesh.
This object stores vertex connectivity and the indices of vertices that were unified while computing the edge topology.
UserData
List of custom information that is attached to this class.
UserDictionary
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use shareable set of information.
UserStringCount
Gets the amount of user strings.
VertexColors
Gets access to the (optional) vertex color collection in this mesh.
Vertices
Gets access to the vertices set of this mesh.

## Methods (222)

Append(IEnumerable<Mesh> meshes)
Append a list of meshes. This function is much more efficient than making repeated calls to Mesh.Append(Mesh) when lots of meshes are being joined into a single large mesh.
Append(Mesh other)
Appends a copy of another mesh to this one and updates indices of appended mesh parts.
Check(TextLog textLog, ref MeshCheckParameters parameters)
Examines the mesh and logs a description of what it finds right or wrong. The various properties the function checks for are described in MeshCheckParameters.
ClearSurfaceData()
Removes surface parameters, curvature parameters and surface statistics from the mesh.
ClearTextureData()
Removes all texture coordinate information from this mesh.
ClosestMeshPoint(Point3d testPoint,Double maximumDistance)
Gets the point on the mesh that is closest to a given test point. Similar to the ClosestPoint function except this returns a MeshPoint class which includes extra information beyond just the location of the closest point.
ClosestPoint(Point3d testPoint, out Point3d pointOnMesh, out Vector3d normalAtPoint,Double maximumDistance)
Gets the point on the mesh that is closest to a given test point.
ClosestPoint(Point3d testPoint, out Point3d pointOnMesh,Double maximumDistance)
Gets the point on the mesh that is closest to a given test point.
ClosestPoint(Point3d testPoint)
Gets the point on the mesh that is closest to a given test point.
CollapseFacesByArea(Double lessThanArea,Double greaterThanArea)
Collapses multiple mesh faces, with areas less than LessThanArea and greater than GreaterThanArea, based on the principles found in Stan Melax's mesh reduction PDF, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf
CollapseFacesByByAspectRatio(Double aspectRatio)
Collapses a multiple mesh faces, determined by face aspect ratio, based on criteria found in Stan Melax's polygon reduction, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf
CollapseFacesByEdgeLength(Boolean bGreaterThan,Double edgeLength)
Collapses multiple mesh faces, with greater/less than edge length, based on the principles found in Stan Melax's mesh reduction PDF, see http://pomax.nihongoresources.com/downloads/PolygonReduction.pdf
ColorAt(MeshPoint meshPoint)
Evaluate a mesh color at a set of barycentric coordinates.
ColorAt(Int32 faceIndex,Double t0,Double t1,Double t2,Double t3)
Evaluate a mesh normal at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by <b>MeshPoint.T</b> .
Compact()
Removes any unreferenced objects from arrays, re-indexes as needed and shrinks arrays to minimum required size.
ComponentIndex()
If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.
ComputeAutoCreaseInformation()
Do not use this method. Length: top.Mesh.Vertices.Count
ComputeCurvatureApproximation(Int32 type,Double[] perVertexCurvatures)
Compute an approximation of the discrete curvatures of the mesh vertices, according to which type of curvature information is requested. This method will not yield meaningful values on nonmanifold vertices, and nan on naked vertices. For now, this method operates solely on the mesh topology (the fully welded mesh), but distribtes the result across all the ordinary vertices. This method is a const and thread-safe method and will leave the m_K array untouched. An integer indicating which curvature is desired. gaussian_curvature = 1, mean_curvature = 2, minimum unsigned radius of curvature = 3, maximum unsigned radius of curvature = 4 Resulting curvature array on success, None on failure. On success, the length of the array is the number of vertices.
ComputeThickness(IEnumerable<Mesh> meshes,Double maximumThickness,Double sharpAngle,CancellationToken cancelToken)
Compute thickness metrics for this mesh.
ComputeThickness(IEnumerable<Mesh> meshes,Double maximumThickness,CancellationToken cancelToken)
Compute thickness metrics for this mesh.
ComputeThickness(IEnumerable<Mesh> meshes,Double maximumThickness)
Compute thickness metrics for this mesh.
ConstructConstObject(Object parentObject,Int32 subobjectIndex)
Assigns a parent object and a sub-object index to this.
CopyFrom(Mesh other)
Copies mesh values into this mesh from another mesh.
CreateBooleanDifference(IEnumerable<Mesh> firstSet, IEnumerable<Mesh> secondSet, MeshBooleanOptions options,Result result)
Computes the solid difference of two sets of Meshes.
CreateBooleanDifference(IEnumerable<Mesh> firstSet, IEnumerable<Mesh> secondSet)
Computes the solid difference of two sets of Meshes.
CreateBooleanIntersection(IEnumerable<Mesh> firstSet, IEnumerable<Mesh> secondSet, MeshBooleanOptions options, out Result result)
Computes the solid intersection of two sets of meshes.
CreateBooleanIntersection(IEnumerable<Mesh> firstSet, IEnumerable<Mesh> secondSet)
Computes the solid intersection of two sets of meshes.
CreateBooleanSplit(IEnumerable<Mesh> meshesToSplit, IEnumerable<Mesh> meshSplitters, MeshBooleanOptions options, out Result result)
Splits a set of meshes with another set.
CreateBooleanSplit(IEnumerable<Mesh> meshesToSplit, IEnumerable<Mesh> meshSplitters)
Splits a set of meshes with another set.
CreateBooleanUnion(IEnumerable<Mesh> meshes, MeshBooleanOptions options,Result commandResult)
Computes the solid union of a set of meshes.
CreateBooleanUnion(IEnumerable<Mesh> meshes,Double tolerance)
Computes the solid union of a set of meshes.
CreateBooleanUnion(IEnumerable<Mesh> meshes)
Computes the solid union of a set of meshes. WARNING: Use the overload that takes a tolerance or options.
CreateContourCurves(Mesh meshToContour, Plane sectionPlane,Double tolerance)
Constructs contour curves for a mesh, sectioned at a plane.
CreateContourCurves(Mesh meshToContour, Plane sectionPlane)
(Old call maintained for compatibility.)
CreateContourCurves(Mesh meshToContour, Point3d contourStart, Point3d contourEnd,Double interval,Double tolerance)
Constructs contour curves for a mesh, sectioned along a linear axis.
CreateContourCurves(Mesh meshToContour, Point3d contourStart, Point3d contourEnd,Double interval)
(Old call maintained for compatibility.)
CreateConvexHull3D(IEnumerable<Point3d> points, out int[] hullFacets,Double tolerance,Double angleTolerance)
Attempts to create a 3d convex hull mesh from input points.
CreateExtrusion(Curve profile, Vector3d direction, MeshingParameters parameters)
Constructs a mesh by extruding a curve along a vector.
CreateExtrusion(Curve profile, Vector3d direction)
Constructs a mesh by extruding a curve along a vector.
CreateFromBox(BoundingBox box,Int32 xCount,Int32 yCount,Int32 zCount)
Constructs new mesh that matches a bounding box.
CreateFromBox(Box box,Int32 xCount,Int32 yCount,Int32 zCount)
Constructs new mesh that matches an aligned box.
CreateFromBox(IEnumerable<Point3d> corners,Int32 xCount,Int32 yCount,Int32 zCount)
Constructs new mesh from 8 corner points.
CreateFromBrep(Brep brep, MeshingParameters meshingParameters)
Constructs a mesh from a brep.
CreateFromBrep(Brep brep)
Constructs a mesh from a brep.
CreateFromClosedPolyline(Polyline polyline)
Attempts to create a Mesh that is a triangulation of a simple closed polyline that projects onto a plane.
CreateFromCone(Cone cone,Int32 vertical,Int32 around,Boolean solid,Boolean quadCaps)
Constructs a mesh cone.
CreateFromCone(Cone cone,Int32 vertical,Int32 around,Boolean solid)
Constructs a mesh cone.
CreateFromCone(Cone cone,Int32 vertical,Int32 around)
Constructs a solid mesh cone.
CreateFromCurveExtrusion(Curve curve, Vector3d direction, MeshingParameters parameters, BoundingBox boundingBox)
Constructs a mesh from an extruded curve. This method is designed for projecting curves onto a mesh. In most cases, a better to use <b>Mesh.CreateExtrusion(Curve, Vector3d)</b> .
CreateFromCurvePipe(Curve curve,Double radius,Int32 segments,Int32 accuracy, MeshPipeCapStyle capType,Boolean faceted, IEnumerable<Interval> intervals)
Constructs a new mesh pipe from a curve.
CreateFromCylinder(Cylinder cylinder,Int32 vertical,Int32 around,Boolean capBottom,Boolean capTop,Boolean circumscribe,Boolean quadCaps)
Constructs a mesh cylinder.
CreateFromCylinder(Cylinder cylinder,Int32 vertical,Int32 around,Boolean capBottom,Boolean capTop,Boolean quadCaps)
Constructs a mesh cylinder.
CreateFromCylinder(Cylinder cylinder,Int32 vertical,Int32 around,Boolean capBottom,Boolean capTop)
Constructs a mesh cylinder.
CreateFromCylinder(Cylinder cylinder,Int32 vertical,Int32 around)
Constructs a capped mesh cylinder.
CreateFromExtrusion(Extrusion extrusion, MeshingParameters meshingParameters)
Constructs a mesh from a brep.
CreateFromFilteredFaceList(Mesh original, IEnumerable<bool> inclusion)
Constructs a sub-mesh, that contains a filtered list of faces.
CreateFromIterativeCleanup(IEnumerable<Mesh> meshes,Double tolerance)
Repairs meshes with vertices that are too near, using a tolerance value.
CreateFromLines(Curve[] lines,Int32 maxFaceValence,Double tolerance)
Creates a mesh by analizing the edge structure. Input lines could be from the extraction of edges from an original mesh.
CreateFromPatchSingleFace(Mesh mesh, IEnumerable<ComponentIndex> components)
Creates a single mesh face from the given input.
CreateFromPlanarBoundary(Curve boundary, MeshingParameters parameters,Double tolerance)
Attempts to construct a mesh from a closed planar curve.RhinoMakePlanarMeshes
CreateFromPlanarBoundary(Curve boundary, MeshingParameters parameters)
Do not use this overload. Use version that takes a tolerance parameter instead.
CreateFromPlane(Plane plane, Interval xInterval, Interval yInterval,Int32 xCount,Int32 yCount)
Constructs a planar mesh grid.
CreateFromSphere(Sphere sphere,Int32 xCount,Int32 yCount)
Constructs a mesh sphere.
CreateFromSubD(SubD subd,Int32 displayDensity)
Create a mesh from a SubD limit surface
CreateFromSubDControlNet(SubD subd)
Create a mesh from a SubD control net
CreateFromSubDControlNetWithTextureCoordinates(SubD subd)
Create a mesh from a SubD control net including texture coordinates
CreateFromSurface(Surface surface, MeshingParameters meshingParameters)
Constructs a mesh from a surface
CreateFromSurface(Surface surface)
Constructs a mesh from a surface
CreateFromSurfaceControlNet(Surface surface)
Calculate a mesh representation of a surface's control net.
CreateFromTessellation(IEnumerable<Point3d> points, IEnumerable<IEnumerable<Point3d>> edges, Plane plane,Boolean allowNewVertices)
Attempts to create a mesh that is a triangulation of a list of points, projected on a plane, including its holes and fixed edges.
CreateFromTorus(Torus torus,Int32 vertical,Int32 around)
Constructs a mesh torus.
CreateIcoSphere(Sphere sphere,Int32 subdivisions)
Constructs a icospherical mesh. A mesh icosphere differs from a standard UV mesh sphere in that it's vertices are evenly distributed. A mesh icosphere starts from an icosahedron (a regular polyhedron with 20 equilateral triangles). It is then refined by splitting each triangle into 4 smaller triangles. This splitting can be done several times.
CreatePartitions(Int32 maximumVertexCount,Int32 maximumTriangleCount)
In ancient times (or modern smart phone times), some rendering engines were only able to process small batches of triangles and the CreatePartitions() function was provided to partition the mesh into subsets of vertices and faces that those rendering engines could handle.
CreatePatch(Polyline outerBoundary,Double angleToleranceRadians, Surface pullbackSurface, IEnumerable<Curve> innerBoundaryCurves, IEnumerable<Curve> innerBothSideCurves, IEnumerable<Point3d> innerPoints,Boolean trimback,Int32 divisions)
Construct a mesh patch from a variety of input geometry.
CreateQuadSphere(Sphere sphere,Int32 subdivisions)
Constructs a quad mesh sphere. A quad mesh sphere differs from a standard UV mesh sphere in that it's vertices are evenly distributed. A quad mesh sphere starts from a cube (a regular polyhedron with 6 square sides). It is then refined by splitting each quad into 4 smaller quads. This splitting can be done several times.
CreateRefinedCatmullClarkMesh(Mesh mesh, RefinementSettings settings)
Instantiates a new mesh that represents a Catmull-Clark subdivision of the mesh.
CreateRefinedLoopMesh(Mesh mesh, LoopFormula formula, RefinementSettings settings)
Instantiates a new mesh that represents a Loop subdivision of the mesh.
CreateUnweldedMesh(Mesh mesh)
Creates a new unwelded mesh from an existing mesh. Texture coordinates are ignored.
CreateVertexColorsFromBitmap(RhinoDoc doc, TextureMapping mapping, Transform xform,Bitmap bitmap)
Populate the vertex colors from a bitmap image.
DataCRC(UInt32 currentRemainder)
Returns a CRC calculated from the information that defines the object. This CRC can be used as a quick way to see if two objects are not identical.
DeleteAllUserStrings()
DeleteUserString(String key)
DestroyPartition()
Destroys mesh partition.
DestroyTopology()
Removes topology data, forcing all topology information to be recomputed.
DestroyTree()
Destroys the mesh vertex access tree.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Dispose(Boolean disposing)
Overridden in order to destroy local display cache information
Duplicate()
Constructs a copy of this mesh. This is the same as <b>DuplicateMesh</b> .
Duplicate()
Constructs a deep (full) copy of this object.
DuplicateMesh()
Constructs a copy of this mesh. This is the same as <b>Duplicate</b> .
DuplicateShallow()
Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.
EnsurePrivateCopy()
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
EvaluateMeshGeometry(Surface surface)
If the mesh has SurfaceParameters, the surface is evaluated at these parameters and the mesh geometry is updated.
ExplodeAtUnweldedEdges()
Explode the mesh into sub-meshes where a sub-mesh is a collection of faces that are contained within a closed loop of "unwelded" edges. Unwelded edges are edges where the faces that share the edge have unique mesh vertices (not mesh topology vertices) at both ends of the edge.
ExtendSelectionByEdgeRidge(Int32[] preselectedEdges,Int32 newEdge,Boolean iterative)
Suggests an extension of a selection set by using information related with topology and alignment.
ExtendSelectionByFaceLoop(Int32[] preselectedFaces,Int32 newFace,Boolean iterative)
Suggests an extension of a face selection set by using information related with topology and alignment.
ExtractNonManifoldEdges(Boolean selective)
Extracts, or removes, non-manifold mesh edges.
FileHole(Int32 topologyEdgeIndex)
Given a starting "naked" edge index, this function attempts to determine a "hole" by chaining additional naked edges together until if returns to the start index. Then it triangulates the closed polygon and either adds the faces to the mesh.
FillHoles()
Attempts to determine "holes" in the mesh by chaining naked edges together. Then it triangulates the closed polygons adds the faces to the mesh.
Flip(Boolean vertexNormals,Boolean faceNormals,Boolean faceOrientation,Boolean ngonsBoundaryDirection)
Reverses the direction of the mesh.
Flip(Boolean vertexNormals,Boolean faceNormals,Boolean faceOrientation)
Reverses the direction of the mesh.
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
GetCachedTextureCoordinates(RhinoObject rhinoObject,Texture texture)
Returns cached texture coordinate set based on the texture. Make sure to set up cached texture coordinates for all textures in the material first by calling SetCachedTextureCoordinatesFromMaterial(RhinoObject rhinoObject, Rhino.DocObjects.Material material) If this function returns None then there are no texture coordinates available.
GetCachedTextureCoordinates(Guid textureMappingId)
Call this method to get cached texture coordinates for a texture mapping with the specified Id.
GetNakedEdgePointStatus()
Returns an array of Boolean values equal in length to the number of vertices in this mesh. Each value corresponds to a mesh vertex and is set to True if the vertex is not completely surrounded by faces.
GetNakedEdges()
Returns all edges of a mesh that are considered "naked" in the sense that the edge only has one face.
GetNgonAndFacesCount()
Retrieves the count of items that <b>GetNgonAndFacesEnumerable</b> will provide.
GetNgonAndFacesEnumerable()
Retrieves a complete enumerable, i.e., one that provides an iterator over every face that is present, no matter if defined as a triangle, a quad, or a strictly over-four-sided ngon.
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetOutlines(RhinoViewport viewport)
Constructs the outlines of a mesh. The projection information in the viewport is used to determine how the outlines are projected.
GetOutlines(Plane plane)
Constructs the outlines of a mesh projected against a plane.
GetOutlines(ViewportInfo viewportInfo, Plane plane)
Constructs the outlines of a mesh.
GetPartition(Int32 which)
Retrieves a partition. See <b>CreatePartitions</b> for details.
GetSelfIntersections(Double tolerance, out Polyline[] perforations,Boolean overlapsPolylines, out Polyline[] overlapsPolylinesResult,Boolean overlapsMesh, out Mesh overlapsMeshResult,TextLog textLog,CancellationToken cancel, IProgress<double> progress)
Gets the intersections of this mesh with itself.
GetUnsafeLock(Boolean writable)
Allows to obtain unsafe pointers to the underlying unmanaged data structures of the mesh.
GetUserString(String key)
Gets user string from this geometry.
GetUserStrings()
Gets a copy of all (user key string, user value string) pairs attached to this geometry.
HealNakedEdges(Double distance)
Attempts to "heal" naked edges in a mesh based on a given distance. First attempts to move vertices to neighboring vertices that are within that distance away. Then it finds edges that have a closest point to the vertex within the distance and splits the edge. When it finds one it splits the edge and makes two new edges using that point.
InvalidateCachedTextureCoordinates(Boolean bOnlyInvalidateCachedSurfaceParameterMapping)
Invalidates all cached texture coordinates. Call this function when you have made changes that will affect the texture coordinates on the mesh.
IsManifold()
Returns True if every mesh "edge" has at most two faces.
IsManifold(Boolean topologicalTest,Boolean isOriented,Boolean hasBoundary)
Gets a value indicating whether or not the mesh is manifold. A manifold mesh does not have any edge that borders more than two faces.
IsPointInside(Point3d point,Double tolerance,Boolean strictlyIn)
Determines if a point is inside a solid mesh.
IsValidWithLog(String log)
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
MakeDeformable()
If possible, converts the object into a form that can be accurately modified with "squishy" transformations like projections, shears, an non-uniform scaling.
MatchEdges(Double distance,Boolean rachet)
Moves face edges of an open mesh to meet adjacent face edges. The method will first try to match vertices, and then then it will try to split edges to make the edges match.
MemoryEstimate()
Computes an estimate of the number of bytes that this object is using in memory.
MergeAllCoplanarFaces(Double tolerance,Double angleTolerance)
Merges adjacent coplanar faces into single faces.
MergeAllCoplanarFaces(Double tolerance)
Merges adjacent coplanar faces into single faces.
NonConstOperation()
Clear local cache on non constant calls
NonConstOperation()
For derived classes implementers.
Defines the necessary implementation to free the instance from being constant.
NonConstOperation()
Destroy cache handle
NormalAt(MeshPoint meshPoint)
Evaluate a mesh normal at a set of barycentric coordinates.
NormalAt(Int32 faceIndex,Double t0,Double t1,Double t2,Double t3)
Evaluate a mesh normal at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by MeshPoint.T.
Offset(Double distance,Boolean solidify, Vector3d direction, out List<int> wallFacesOut)
Makes a new mesh with vertices offset a distance along the direction parameter. Optionally, based on the value of solidify, adds the input mesh and a ribbon of faces along any naked edges. If solidify is False it acts exactly as the Offset(distance) function. Returns list of wall faces, i.e. the faces that connect original and offset mesh when solidified.
Offset(Double distance,Boolean solidify, Vector3d direction)
Makes a new mesh with vertices offset a distance along the direction parameter. Optionally, based on the value of solidify, adds the input mesh and a ribbon of faces along any naked edges. If solidify is False it acts exactly as the Offset(distance) function.
Offset(Double distance,Boolean solidify)
Makes a new mesh with vertices offset a distance in the opposite direction of the existing vertex normals. Optionally, based on the value of solidify, adds the input mesh and a ribbon of faces along any naked edges. If solidify is False it acts exactly as the Offset(distance) function.
Offset(Double distance)
Makes a new mesh with vertices offset a distance in the opposite direction of the existing vertex normals. Same as Mesh.Offset(distance, false)
OnSwitchToNonConst()
Performs some memory cleanup if necessary
OnSwitchToNonConst()
Is called when a non-constant operation first occurs.
OnSwitchToNonConst()
Is called when a non-constant operation occurs.
PartitionMesh(Mesh mesh,Int32 maxVertexCount,Int32 maxFaceCount)
Some file formats and rendering engines are only able to process small batches of triangles. Use this function to partition the mesh into subsets of vertices and faces that those file formats and rendering engines can handle.
PatchSingleFace(IEnumerable<ComponentIndex> components)
Creates a single mesh face from the given input. The new mesh will be apppended to this mesh.
PointAt(MeshPoint meshPoint)
Evaluate a mesh at a set of barycentric coordinates.
PointAt(Int32 faceIndex,Double t0,Double t1,Double t2,Double t3)
Evaluates a mesh at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by MeshPoint.T.
PullCurve(Curve curve,Double tolerance)
Gets a polyline approximation of the input curve and then moves its control points to the closest point on the mesh. Then it "connects the points" over edges so that a polyline on the mesh is formed.
PullPointsToMesh(IEnumerable<Point3d> points)
Pulls a collection of points to a mesh.
QuadRemesh(QuadRemeshParameters parameters, IEnumerable<Curve> guideCurves)
Quad remesh this mesh.
QuadRemesh(QuadRemeshParameters parameters)
Quad remesh this mesh.
QuadRemeshAsync(IEnumerable<int> faceBlocks, QuadRemeshParameters parameters, IEnumerable<Curve> guideCurves, IProgress<int> progress,CancellationToken cancelToken)
Quad remesh this mesh asynchronously.
QuadRemeshAsync(QuadRemeshParameters parameters, IEnumerable<Curve> guideCurves, IProgress<int> progress,CancellationToken cancelToken)
Quad remesh this mesh asynchronously.
QuadRemeshAsync(QuadRemeshParameters parameters, IProgress<int> progress,CancellationToken cancelToken)
Quad remesh this mesh asynchronously.
QuadRemeshBrep(Brep brep, QuadRemeshParameters parameters, IEnumerable<Curve> guideCurves)
Create Quad Remesh from a Brep
QuadRemeshBrep(Brep brep, QuadRemeshParameters parameters)
Create QuadRemesh from a Brep Set Brep Face Mode by setting QuadRemeshParameters.PreserveMeshArrayEdgesMode
QuadRemeshBrepAsync(Brep brep, QuadRemeshParameters parameters, IEnumerable<Curve> guideCurves, IProgress<int> progress,CancellationToken cancelToken)
Quad remesh this Brep asynchronously.
QuadRemeshBrepAsync(Brep brep, QuadRemeshParameters parameters, IProgress<int> progress,CancellationToken cancelToken)
Quad remesh this Brep asynchronously.
RebuildMesh(Mesh mesh,Boolean preserveTextureCoordinates,Boolean preserveVertexColors)
Use this function to rebuild meshes that are not acting properly. Vertices and faces are kept. Face normals and vertex normals are recalculated. Surface curvatures, and surfaces parameters are not replaced.
RebuildMesh(Mesh mesh)
Use this function to rebuild meshes that are not acting properly. Vertices and faces are kept. Face normals and vertex normals are recalculated. Texture coordinates, vertex colors, surface curvatures, and surfaces parameters are not replaced.
RebuildNormals()
Removes mesh normals and reconstructs the face and vertex normals based on the orientation of the faces.
Reduce(ReduceMeshParameters parameters,Boolean threaded)
Reduce polygon count
Reduce(ReduceMeshParameters parameters)
Reduce polygon count
Reduce(Int32 desiredPolygonCount,Boolean allowDistortion,Int32 accuracy,Boolean normalizeSize,Boolean threaded)
Reduce polygon count
Reduce(Int32 desiredPolygonCount,Boolean allowDistortion,Int32 accuracy,Boolean normalizeSize,CancellationToken cancelToken, IProgress<double> progress,String problemDescription,Boolean threaded)
Reduce polygon count
Reduce(Int32 desiredPolygonCount,Boolean allowDistortion,Int32 accuracy,Boolean normalizeSize,CancellationToken cancelToken, IProgress<double> progress,String problemDescription)
Reduce polygon count
Reduce(Int32 desiredPolygonCount,Boolean allowDistortion,Int32 accuracy,Boolean normalizeSize)
Reduce polygon count
ReleaseUnsafeLock(MeshUnsafeLock meshData)
Updates the Mesh data with the information that was stored via the <b>MeshUnsafeLock</b> .
RequireIterativeCleanup(IEnumerable<Mesh> meshes,Double tolerance)
Analyzes some meshes, and determines if a pass of CreateFromIterativeCleanup would change the array.
All available cleanup steps are used. Currently available cleanup steps are:
- mending of single precision coincidence even though double precision vertices differ.
- union of nearly identical vertices, irrespectively of their origin.
- removal of t-joints along edges.
Rotate(Double angleRadians, Vector3d rotationAxis, Point3d rotationCenter)
Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).
Scale(Double scaleFactor)
Scales the object by the specified factor. The scale is centered at the origin.
SetCachedTextureCoordinates(TextureMapping tm, ref Transform xf)
Set cached texture coordinates using the specified mapping.
SetCachedTextureCoordinatesFromMaterial(RhinoObject rhinoObject,Material material)
Sets up cached texture coordinate set for each texture in the material. Textures in the Material define which mapping channels are used and the RhinoObject defines what texture mapping is used for each mapping channel. After this method is called all necessary texture coordinate sets are cached and correct texture coordinates for each texture can be fetched using GetCachedTextureCoordinates(RhinoObject rhinoObject, Rhino.DocObjects.Texture texture) If any texture coordinates are already cached they will not be re-computed.
SetSurfaceParametersFromTextureCoordinates()
If the mesh does not have surface evaluation parameters, has texture coordinates, and the surface parameters can be set in a way so the existing texture coordinates can be computed from the surface parameters, then this function sets the surface parameters. This is useful when meshes that have texture coordinates and do not have surface parameters want to set the surface parameters in a way so that the texture mapping of type TextureMappingType.SurfaceParameters will restore the texture coordinates.
SetTextureCoordinates(TextureMapping tm, Transform xf,Boolean lazy,Boolean seamCheck)
Set texture coordinates using given mapping and applying given transform. Set lazy to False to generate texture coordinates right away.
SetTextureCoordinates(TextureMapping tm, Transform xf,Boolean lazy)
Set texture coordinates using given mapping and applying given transform. Set lazy to False to generate texture coordinates right away.
SetUserString(String key,String value)
Attach a user string (key,value combination) to this geometry.
ShrinkWrap(IEnumerable<GeometryBase> geometryBases, ShrinkWrapParameters parameters, MeshingParameters meshingParameters,CancellationToken token)
Creates a unified ShrinkWrap mesh from a collection of GeometryBase objects. returns None or error on failure Supports cancellation during volumetric calculations. geometryBase mesh creation is not cancellable
ShrinkWrap(IEnumerable<GeometryBase> geometryBases, ShrinkWrapParameters parameters, MeshingParameters meshingParameters)
Creates a unified ShrinkWrap mesh from a collection of GeometryBase objects. returns None or error on failure
ShrinkWrap(IEnumerable<Mesh> meshes, ShrinkWrapParameters parameters,CancellationToken token)
Creates a unified ShrinkWrap mesh from a collection of input meshes. Returns None on error or failure. Supports cancellation during volumetric calculations.
ShrinkWrap(IEnumerable<Mesh> meshes, ShrinkWrapParameters parameters)
Creates a unified ShrinkWrap mesh from a collection of input meshes. Returns None on error or failure.
ShrinkWrap(PointCloud pointCloud, ShrinkWrapParameters parameters,CancellationToken token)
Creates a unified ShrinkWrap mesh from a point cloud returns None on error or failure Supports cancellation during volumetric calculations.
ShrinkWrap(PointCloud pointCloud, ShrinkWrapParameters parameters)
Creates a unified ShrinkWrap mesh from a point cloud returns None on error or failure
ShrinkWrap(ShrinkWrapParameters parameters,CancellationToken token)
Returns a ShrinkWrapped mesh or None when a mesh was not created or error. Supports cancellation during volumetric calculations.
ShrinkWrap(ShrinkWrapParameters parameters)
Returns a ShrinkWrapped mesh or None when a mesh was not created or error.
Smooth(IEnumerable<int> vertexIndices,Double smoothFactor,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem, Plane plane)
Smooths part of a mesh by averaging the positions of mesh vertices in a specified region.
Smooth(IEnumerable<int> vertexIndices,Double smoothFactor,Int32 numSteps,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem, Plane plane)
Smooths part of a mesh by averaging the positions of mesh vertices in a specified region.
Smooth(Double smoothFactor,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem, Plane plane)
Smooths a mesh by averaging the positions of mesh vertices in a specified region.
Smooth(Double smoothFactor,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem)
Smooths a mesh by averaging the positions of mesh vertices in a specified region.
Smooth(Double smoothFactor,Int32 numSteps,Boolean bXSmooth,Boolean bYSmooth,Boolean bZSmooth,Boolean bFixBoundaries, SmoothingCoordinateSystem coordinateSystem, Plane plane)
Smooths a mesh by averaging the positions of mesh vertices in a specified region.
SolidOrientation()
Determines orientation of a "solid" mesh.
Split(IEnumerable<Mesh> meshes,Double tolerance,Boolean splitAtCoplanar,Boolean createNgons, TextLog textLog,CancellationToken cancel, IProgress<double> progress)
Split a mesh with a collection of meshes.
Split(IEnumerable<Mesh> meshes,Double tolerance,Boolean splitAtCoplanar, TextLog textLog,CancellationToken cancel, IProgress<double> progress)
Split a mesh with a collection of meshes.
Split(IEnumerable<Mesh> meshes)
Split a mesh with a collection of meshes. Suggestion: upgrade to overload with tolerance. Does not split at coplanar intersections.
Split(Mesh mesh)
Split a mesh with another mesh. Suggestion: upgrade to overload with tolerance.
Split(Plane plane)
Split a mesh by an infinite plane.
SplitDisjointPieces()
Splits up the mesh into its unconnected pieces.
SplitMesh(Mesh mesh,Int32 maxCount,Boolean countSum,Boolean countTriangles)
Some file formats and rendering engines are only able to process small batches of triangles. Use this function to split the mesh into subsets of vertices and faces that those file formats and rendering engines can handle.
SplitWithProjectedPolylines(IEnumerable<PolylineCurve> curves,Double tolerance, TextLog textLog,CancellationToken cancel, IProgress<double> progress)
Splits a mesh by adding edges in correspondence with input polylines, and divides the mesh at partitioned areas. Polyline segments that are measured not to be on the mesh will be ignored.
SplitWithProjectedPolylines(IEnumerable<PolylineCurve> curves,Double tolerance)
Splits a mesh by adding edges in correspondence with input polylines, and divides the mesh at partitioned areas. Polyline segments that are measured not to be on the mesh will be ignored.
Subdivide()
Subdivides the faces of the mesh.
Subdivide(IEnumerable<int> faceIndices)
Subdivides specific faces of the mesh.
ToJSON(SerializationOptions options)
Create a JSON string representation of this object
Transform(Transform xform)
Transforms the geometry. If the input Transform has a SimilarityType of OrientationReversing, you may want to consider flipping the transformed geometry after calling this function when it makes sense. For example, you may want to call Flip() on a Brep after transforming it.
Translate(Double x,Double y,Double z)
Translates the object along the specified vector.
Translate(Vector3d translationVector)
Translates the object along the specified vector.
UnifyNormals()
Attempts to fix inconsistencies in the directions of mesh faces in a mesh. This function does not modify mesh vertex normals, it rearranges the mesh face winding and face normals to make them all consistent. Note, you may want to call Mesh.Normals.ComputeNormals() to recompute vertex normals after calling this functions.
UnifyNormals(Boolean countOnly)
Attempts to fix inconsistencies in the directions of mesh faces in a mesh. This function does not modify mesh vertex normals, it rearranges the mesh face winding and face normals to make them all consistent. Note, you may want to call Mesh.Normals.ComputeNormals() to recompute vertex normals after calling this functions.
Unweld(Double angleToleranceRadians,Boolean modifyNormals)
Makes sure that faces sharing an edge and having a difference of normal greater than or equal to angleToleranceRadians have unique vertices along that edge, adding vertices if necessary.
UnweldEdge(IEnumerable<int> edgeIndices,Boolean modifyNormals)
Adds creases to a smooth mesh by creating coincident vertices along selected edges.
UnweldVertices(IEnumerable<int> topologyVertexIndices,Boolean modifyNormals)
Ensures that faces sharing a common topological vertex have unique indices into the <b>Collections.MeshVertexList</b> collection.
Volume()
Compute volume of the mesh.
Weld(Double angleToleranceRadians)
Makes sure that faces sharing an edge and having a difference of normal less than or equal to angleToleranceRadians share vertices along that edge, vertex normals are averaged.
WithDisplacement(MeshDisplacementInfo displacement)
Constructs new mesh from the current one, with displacement applied to it.
WithEdgeSoftening(Double softeningRadius,Boolean chamfer,Boolean faceted,Boolean force,Double angleThreshold)
Constructs new mesh from the current one, with edge softening applied to it.
WithShutLining(Boolean faceted,Double tolerance, IEnumerable<ShutLiningCurveInfo> curves)
Constructs new mesh from the current one, with shut lining applied to it.
