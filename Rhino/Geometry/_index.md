# Rhino.Geometry

## Types (226)

- [[AngularDimension]] — Represents a dimension of an entity that can be measured with an angle.
- [[AnnotationBase]] — Provides a common base class to all annotation geometry.  
This class refers to the geometric element that is independen
- [[AnnotationType]] — ON::AnnotationType identifies the type of an annotation object derived from ON_Annotation.
- [[Arc]] — Represents the value of a plane, two angles and a radius in a sub-curve of a three-dimensional circle.  
The curve is pa
- [[ArcCurve]] — Represent arcs and circles.  
ArcCurve.IsCircle returns True if the curve is a complete circle.
- [[AreaMassProperties]] — Contains static initialization methods and allows access to the computed metrics of area, area centroid and area moments
- [[Arrowhead]] — Arrowhead used by annotation
- [[BezierCurve]] — Represents a Bezier curve.  
Note: as an exception, the bezier curve is not derived from .
- [[BezierSurface]] — Represents a Bezier surface.
- [[BlendContinuity]] — Used in curve and surface blending and matching functions.
- [[BlendType]] — Blend types used for creating filleted Brep edges
- [[BoundingBox]] — Represents the value of two points in a bounding box defined by the two extreme corner points.  
This box is therefore a
- [[Box]] — Represents the value of a plane and three intervals in an orthogonal, oriented box that is not necessarily parallel to t
- [[Brep]] — Boundary Representation. A surface or polysurface along with trim curve information.
- [[BrepEdge]] — Represents a single edge curve in a Brep object.
- [[BrepEdgeFilletDistance]] — Fillet distances along a BrepEdge
- [[BrepFace]] — Provides strongly-typed access to brep faces.  
A Brep face is composed of one surface and trimming curves.
- [[BrepFace.ShrinkDisableSide]] — Defines bitwise mask flags indicating what side of a surface to not shrink.
- [[BrepLoop]] — Represent a single loop in a Brep object. A loop is composed of a list of trim curves.
- [[BrepLoopType]] — Each brep loop has a defined type, e.g. outer, inner or point on surface.
- [[BrepRegion]] — Represents a brep topological region that has sides.
- [[BrepRegionFaceSide]] — Represents a side of a <b>BrepRegion</b> entity.
- [[BrepSolidOrientation]] — Enumerates all possible Solid Orientations for a Brep.
- [[BrepTrim]] — Brep trim information is stored in BrepTrim classes. Brep.Trims is an array of all the trims in the brep. A BrepTrim is 
- [[BrepTrimType]] — Each brep trim has a defined type.
- [[BrepVertex]] — Brep vertex information
- [[Centermark]] — Represents a center mark dimension.
- [[Circle]] — Represents a circle in 3D.  
The values used are a radius and an orthonormal frame of the plane containing the circle,  
- [[ClippingPlaneSurface]] — Represents a planar surface that is used as clipping plane in viewports. A clipping plane object maintains a list of vie
- [[ComponentIndex]] — Represents an index of an element contained in another object.
- [[ComponentIndexType]] — Defines enumerated values to represent component index types.
- [[ComponentStatus]] — Provides information about selection, highlighting, visibility, editability and integrity states of a component.  
This 
- [[Concavity]] — Enumerates the possible types of edge concavity types.
- [[Cone]] — Represents the center plane, radius and height values in a right circular cone.
- [[ConicSectionType]] — Defines enumerated values for types of conic sections.
- [[Continuity]] — Provides enumerated values for continuity along geometry, such as continuous first derivative or continuous unit tangent
- [[ControlPoint]] — Represents control point geometry with three-dimensional position and weight.
- [[Curve]] — Represents a base class that is common to most RhinoCommon curve types.  
A curve represents an entity that can be all v
- [[CurveBooleanRegions]] — Represents the results of a Curve.CreateBooleanRegions calculation.
- [[CurveEnd]] — Defines the extremes of a curve through a flagged enumeration.
- [[CurveEvaluationSide]] — Defines enumerated values for the options that defines a curve evaluation side when evaluating kinks.
- [[CurveExtensionStyle]] — Defines enumerated values for styles to use during curve extension, such as "Line", "Arc" or "Smooth".
- [[CurveKnotStyle]] — Defines enumerated values for knot spacing styles in interpolated curves.
- [[CurveOffsetCornerStyle]] — Defines enumerated values for all implemented corner styles in curve offsets.
- [[CurveOffsetEndStyle]] — Defines enumerated values for all implemented end styles in curve offsets.
- [[CurveOrientation]] — Defines enumerated values for closed curve orientations.
- [[CurveProxy]] — Represent curve geometry. Usually this is part of another piece of geometry that can be represented as a "proxy".
- [[CurveSimplifyOptions]] — Enumerates the options to use when simplifying a curve.
- [[Cylinder]] — Represents the values of a plane, a radius and two heights -on top and beneath- that define a right circular cylinder.
- [[DetailView]] — Represents a view of the model placed on a page layout.
- [[DevelopableSrf]] — Helpers for developable surface functions
- [[Dimension]] — Base class for dimensions
- [[Dimension.ForceArrow]] — OBSOLETE enum do not use.
- [[Dimension.ForceText]] — OBSOLETE enum do not use.
- [[DistancingMode]] — Defines how offset and similar operations should work.
- [[EdgeAdjacency]] — Enumerates all possible Topological Edge adjacency types.
- [[Ellipse]] — Represents the values of a plane and the two semi-axes radii in an ellipse.
- [[ExtrudeCornerType]] — Corner types used for creating a tapered extrusion
- [[Extrusion]] — Represents an extrusion, or objects such as beams or linearly extruded elements, that can be represented by profile curv
- [[FilletSurfaceSplitType]] — RhinoFilletSurfaceSplitType
- [[GeometryBase]] — Provides a common base for most geometric classes. This class is abstract.
- [[Hatch]] — Represents a hatch in planar boundary loop or loops. This is a 2d entity with a plane defining a local coordinate system
- [[HermiteSurface]] — Create an ON_NurbsSurface satisfying Hermite interpolation conditions at a grid of points.
- [[HiddenLineDrawing]] — Represents a hidden line drawing object. A hidden line drawing consists of curves generated from source objects. The cur
- [[HiddenLineDrawingObject]] — Represents an object added to a HiddenLineDrawing
- [[HiddenLineDrawingObjectCurve]] — Curves generated from source objects which correspond to edges, and silhouettes of source objects and intersections with
- [[HiddenLineDrawingParameters]] — Input used for computing a hidden line drawing
- [[HiddenLineDrawingPoint]] — Points generated from source objects which correspond to point and point cloud source objects.
- [[HiddenLineDrawingPoint.Visibility]] — The different types of HiddenLineObjectPoint visibility
- [[HiddenLineDrawingSegment]] — The results of HiddenLineDrawing calculation are a collection of segments. A segment is a sub-curve of a HiddenLineDrawi
- [[HiddenLineDrawingSegment.SideFill]] — When a silhouette is projected on the image plane (determined by the camera location or direction), and projects to a cu
- [[HiddenLineDrawingSegment.Visibility]] — The different types of HiddenLineDrawingSegment visibility
- [[InstanceDefinitionGeometry]] — Represents a block definition in a File3dm. This is the same as Rhino.DocObjects.InstanceDefinition, but not associated 
- [[InstanceReferenceGeometry]] — Represents a reference to the geometry in a block definition.
- [[Interpolator]] — Exposes a set of standard numeric interpolation algorithms.
- [[Interval]] — Represents an interval in one-dimensional space, that is defined as two extrema or bounds.
- [[InvalidDimensionStyleIdException]] — General exception that can be thrown by annotations
- [[IsoStatus]] — Defines enumerated values for isoparametric curve direction on a surface, such as X or Y, and curve sides, such as North
- [[KnotStyle]] — Knot styles for NURBS curves and surfaces. If a knot vector meets the conditions of two styles, then the style with the 
- [[Leader]] — Leader geometry class
- [[LengthMassProperties]] — Contains static initialization methods and allows access to the computed metrics of length, length centroid, and length 
- [[Light]] — Represents a light that shines in the modeling space.
- [[Light.Attenuation]] — Types of light attenuation available.
- [[LightStyle]] — Defines enumerated values to represent light styles or types, such as directional or spotlight.
- [[Line]] — Represents the value of start and end points in a single line segment.
- [[LinearDimension]] — Represents a linear dimension
- [[LineCurve]] — Represents a linear curve.
- [[LoftType]] — Specifies enumerated constants for all supported loft types.
- [[MatchSrfSettings]] — Settings for matching a surface edge to other edge(s)
- [[Matrix]] — Represents an arbitrarily sized matrix of <b>double</b> -precision floating point numbers. If you are working with a 4x4
- [[Mesh]] — Represents a geometry type that is defined by vertices and faces.  
This is often called a face-vertex mesh.
- [[MeshBooleanOptions]] — Contains a set of data to pass to boolean options.
- [[MeshCheckParameters]] — Output of a mesh checking operations.
- [[MeshDisplacementInfo]] — Contains mesh displacement information.
- [[MeshExtruder]] — Extrudes a mesh and provides preview
- [[MeshExtruderFaceDirectionMode]] — Defines how mesh extruder decides orients faces
- [[MeshExtruderParameterMode]] — Parameter mode for creating texture coordinates and surface parameters
- [[MeshFace]] — Represents the values of the four indices of a mesh face quad.  
If the third and fourth values are the same, this face 
- [[MeshingParameters]] — Represents settings used for creating a mesh representation of a brep or surface.
- [[MeshingParameterStyle]] — Type of Mesh Parameters used by the RhinoDoc for meshing objects
- [[MeshingParameterTextureRange]] — Defines how to pack render/meshes textures.
- [[MeshNgon]] — Represents a mesh ngon.  
When retrieved from the Ngon property of a mesh,   this contains faces that have edge valence 
- [[MeshPart]] — Represents a portion of a mesh for partitioning
- [[MeshPipeCapStyle]] — Enumerates methods to end a mesh pipe.
- [[MeshPoint]] — Represents a point that is found on a mesh.
- [[MeshThicknessMeasurement]] — Thickness measurement used in the mesh thickness solver.
- [[MeshType]] — Defines enumerated values for various mesh types.
- [[MeshUnsafeLock]] — Permits access to the underlying mesh raw data structures in an unsafe way.
- [[MeshUnwrapMethod]] — Unwrapping method used
- [[MeshUnwrapper]] — Unwraps meshes and stores the result in their texture coordinates
- [[MorphControl]] — Represents a geometry that is able to control the morphing behavior of some other geometry.
- [[NurbsCurve]] — Represents a Non Uniform Rational B-Splines (NURBS) curve.
- [[NurbsCurve.NurbsCurveEndConditionType]] — What end conditions to set
- [[NurbsMultiMatcher.EdgeContinuityOption]]
- [[NurbsMultiMatcher.FreeEdgeMovementOption]]
- [[NurbsMultiMatcher.InteriorMovementOption]]
- [[NurbsMultiMatcher.SolverOption]]
- [[NurbsSurface]] — Represents a Non Uniform Rational B-Splines (NURBS) surface.
- [[OrdinateDimension]] — Represents an ordinate dimension
- [[OrdinateDimension.MeasuredDirection]] — Ordinate dimension measures x or y direction
- [[Particle]] — Represents a simple particle.  
This base class only defines position and display properties (size, color, bitmap id).  
- [[ParticleSystem]]
- [[PipeCapMode]] — Styles used for creating Brep pipes.
- [[Plane]] — Represents the value of a center point and two axes in a plane in three dimensions.
- [[PlaneFitResult]] — Enumerates all possible outcomes of a Least-Squares plane fitting operation.
- [[PlaneSurface]] — Represents a plane surface.
- [[Point]] — Represents a geometric point.  
This is fundamentally a class that derives from    and contains a single  location.
- [[Point2d]] — Represents the two coordinates of a point in two-dimensional space, using <b>double</b> -precision floating point number
- [[Point2f]] — Represents the two coordinates of a point in two-dimensional space, using <b>Single</b> -precision floating point number
- [[Point3d]] — Represents the three coordinates of a point in three-dimensional space, using <b>double</b> -precision floating point va
- [[Point3dGrid]] — Represents a rectangular grid of 3D points.
- [[Point3f]] — Represents the three coordinates of a point in three-dimensional space, using <b>Single</b> -precision floating point nu
- [[Point4d]] — Represents the four coordinates of a point in four-dimensional space.  
The W (fourth) dimension is often considered the
- [[PointCloud]] — Represents a collection of coordinates with optional normal vectors and colors.
- [[PointCloudItem]] — Represents a single item in a point cloud. A PointCloud item always has a location, but it has an optional normal vector
- [[PointCloudUnsafeLock]] — Permits access to the underlying PointCloud raw data structures in an unsafe way.
- [[PointContainment]] — Defines enumerated values for closed curve/point spatial relationships.
- [[PointFaceRelation]] — Enumerates the possible point/BrepFace spatial relationships.
- [[PolyCurve]] — Represents a curve that is the result of joining several (possibly different) types of curves.
- [[Polyline]] — Represents an ordered set of points connected by linear segments.  
Polylines are closed if start and end points coincid
- [[PolylineCurve]] — Represents the geometry of a set of linked line segments.  
This is fundamentally a class that derives from    and inter
- [[PreserveEnd]] — Preserves, or maintains, the shape of the opposite the one being edited.
- [[PreserveIsoCurveMethod]] — The way the surface iso-lines align with the target
- [[QuadRemeshParameters]] — Parameters for QuadRemesh method
- [[QuadRemeshSymmetryAxis]] — Symmetrical meshing axis
- [[Quaternion]] — Represents the four coefficient values in a quaternion.  
The first value a is the real part,   while the rest multiplie
- [[RadialDimension]] — Represents a dimension of a circular entity that can be measured with radius or diameter.
- [[RailType]] — Rail types used for creating filleted Brep edges
- [[Ray3d]] — Represents an immutable ray in three dimensions, using position and direction.
- [[Rectangle3d]] — Represents the values of a plane and two intervals that form an oriented rectangle in three dimensions.
- [[ReduceMeshParameters]] — Parameters for Reduce method
- [[RefitTrimKnotMode]] — The mode for adding kinots to the surface for fitting
- [[RefitTrimSectionMode]] — The mode for dividing the surface into sections
- [[RegionContainment]] — Defines enumerated values for closed curve/closed curve relationships.
- [[RevSurface]] — Represents a surface of revolution.  
Revolutions can be incomplete (they can form arcs).
- [[RibbonOffsetParameters]] — Advanced parameters for RibbonOffset Parameters mimic the RibbonOffset Command.
- [[RibbonOffsetSurfaceMethod]] — Enum for RibbonOffset surface generation
- [[RTree]] — Represents a spatial search structure based on implementations of the R-tree algorithm by Toni Gutman.
- [[RTreeEventArgs]] — Represents event data that is passed when an item that meets certain criteria is found and the passed RTree event is rai
- [[ShrinkWrapParameters]] — Parameters for ShrinkWrap method
- [[ShutLiningCurveInfo]] — Contains shutlining curve information. This is used in <b>Mesh.WithShutLining</b> .
- [[Silhouette]] — Information about silhouette curves that are generated from geometry (surfaces, brep faces, meshes)
- [[SilhouetteType]] — Enumerates the different types of silhouettes and their origins.
- [[SmoothingCoordinateSystem]] — The direction of the smoothing used by Curve, Surface, and Mesh Smooth.
- [[SpaceMorph]] — Represents a spacial, Euclidean morph.
- [[Sphere]] — Represents the plane and radius values of a sphere.
- [[SquishDeformation]] — The types of deformation allowed in the squish process
- [[Squisher]] — class used to wrap Squish functions
- [[SquishFlatteningAlgorithm]] — Represents the type of flattening to use
- [[SquishParameters]] — Parameters used by the 'Squish' command flattening algorithm
- [[SubD]] — Subdivision surface
- [[SubD.NurbsSurfaceType]] — ON_SubD::NurbsSurfaceType specifies what type of NURBS surfaces are returned by ON_SubD.GetSurfaceNurbsFragments()
- [[SubDAutomaticMeshToSubDContext]] — ON_SubD::AutomaticMeshToSubDContext identifies a context where meshes can automatically be converted to subds.
- [[SubDChainType]] — SubD::ChainType specifies what edge and vertex tag tests are used when creating edge chains.
- [[SubDComponent]] — A part of SubD geometry. Common base class for vertices, faces, and edges
- [[SubDComponentLocation]] — The ON_SubDComponentLocation enum is used when an ON_SubD component is referenced and it is important to distinguish bet
- [[SubDCreationOptions]] — Options used for creating a SubD
- [[SubDCreationOptions.ConcaveCornerOption]] — Defines how concave corners are treated.
- [[SubDCreationOptions.ConvexCornerOption]] — Defines how convex corners are treated.
- [[SubDCreationOptions.InteriorCreaseOption]] — Specifies the test used to determine when an interior mesh edge generates an interior SubD creased edge.
- [[SubDCreationOptions.TextureCoordinateOption]] — Specifies how texture coordinate information is transferred from the mesh to the SubD.
- [[SubDDisplayParameters]] — A collection of parameters that are passed to functions that calculate a various representations of SubD objects.
- [[SubDDisplayParameters.Density]] — Density enumeration
- [[SubDEdge]] — Single edge of a SubD
- [[SubDEdgeTag]] — ON_SubDEdgeTag identifies the type of subdivision edge.  Different tags use different subdivision algorithms to calculat
- [[SubDEdgeType]] — ON_SubDEdgeType describes a subdivision edge. ON_SubDEdgeType is typically used when generating text descriptions or fil
- [[SubDEndCapStyle]] — ON_SubDEndCapStyle enumerates the type of end caps functions like ON_SubD::CreateCylinder will create. Use ON_SubDEndCap
- [[SubDFace]] — Single face of a SubD
- [[SubDFriendlyKnotType]] — ON_SubD::SubDFriendlyKnotType identifies the types of subd friendly NURBS knot vectors. SubD friendly NURBS curves and s
- [[SubDFromSurfaceMethods]] — ON_SubDFromSurfaceParameters::Method are ways to create a SubD from a surface.
- [[SubDHashType]] — ON_SubDHashType used used to specify what type of SubD information is hashed (topology or geometry).
- [[SubDPatchStyle]] — SubD::PatchStyle identifies the style of patch used to fill holes.
- [[SubDSurfaceInterpolator]] — Interpolate some or all of the vertices limit surface positions in a SubD to specified locations. NB: It is recommended 
- [[SubDSurfaceInterpolator.MaximumCounts]] — Stores maximum count values for the solver to work in reasonable time.
- [[SubDTextureCoordinateType]] — ON_SubDTextureCoordinateType identifies the way ON_SubDMeshFragment texture coordinates are set from an ON_SubDFace.
- [[SubDToBrepOptions]] — Options used for converting a SubD to a Brep
- [[SubDToBrepOptions.ExtraordinaryVertexProcessOption]] — ON_SubDToBrepParameters::Vertex identifies the options for post processing extraorindary vertices.
- [[SubDVertex]] — Single vertex of a SubD
- [[SubDVertexFacetType]] — Summarizes the number of edges in faces in the whole object.
- [[SubDVertexTag]] — ON_SubDVertexTag identifies the type of subdivision vertex.  Different tags use different subdivision algorithms to dete
- [[SumSurface]] — Represents a sum surface, or an extrusion of a curve along a curved path.
- [[Surface]] — Represents a base class that is common to most RhinoCommon surface types.  
A surface represents an entity that can be a
- [[SurfaceCurvature]] — Maintains computed information for surface curvature evaluation.
- [[SurfaceFilletBase]] — New interactive FilletSrf
- [[SurfaceProxy]] — Provides a base class to brep faces and other surface proxies.
- [[SweepBlend]] — Blend types for creating swept surfaces
- [[SweepFrame]] — Frame types for creating swept surfaces
- [[SweepMiter]] — Miter types for creating swept surfaces
- [[SweepOneRail]] — Utility class for generating Breps by sweeping cross section curves over a single rail curve. Note, this class has been 
- [[SweepRebuild]] — Rebuild types for creating swept surfaces
- [[SweepTwoRail]] — Utility class for generating Breps by sweeping cross section curves over two rail curves. Note, this class has been supe
- [[TextDot]] — Represents a text dot, or an annotation entity with text that always faces the camera and always has the same size.  
Th
- [[TextEntity]]
- [[TextJustification]] — Specifies enumerated constants used to indicate the internal alignment and justification of text.
- [[TextRunType]]
- [[Torus]] — Represents the value of a plane and two radii in a torus that is oriented in three-dimensional space.
- [[Transform]] — Represents the values in a 4x4 transform matrix.  
This is parallel to C++ ON_Xform.
- [[TransformRigidType]] — Lists all possible outcomes for rigid transformation.
- [[TransformSimilarityType]] — Lists all possible outcomes for transform similarity.
- [[Triangle3d]] — Represents a triangle, modeled using double three points that use double-precision floating point numbers.
- [[Unroller]] — Represents the operation of unrolling a single surface.
- [[Vector2d]] — Represents the two components of a vector in two-dimensional space, using <b>double</b> -precision floating point number
- [[Vector2f]] — Represents the two components of a vector in two-dimensional space, using <b>Single</b> -precision floating point number
- [[Vector3d]] — Represents the three components of a vector in three-dimensional space, using <b>double</b> -precision floating point nu
- [[Vector3f]] — Represents the three components of a vector in three-dimensional space, using <b>Single</b> -precision floating point nu
- [[VolumeMassProperties]] — Contains static initialization methods and allows access to the computed metrics of volume, volume centroid and volume m
