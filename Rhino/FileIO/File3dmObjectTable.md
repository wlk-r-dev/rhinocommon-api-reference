# File3dmObjectTable

File3dmObjectTable
File3dmObjectTable class
Represents a simple object table for a file that is open externally. This class mimics Rhino.DocObjects.Tables.ObjectTable while providing external access to the file.
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→File3dmCommonComponentTable<File3dmObject>→File3dmObjectTable**


### Derived Classes:

Namespace: Rhino.FileIO

## Properties (4)

ComponentType
Returns <b>ModelComponentType.ModelGeometry</b> .
ComponentType
Returns the actual component type of a table.
Count
Returns the total amount of items in the object table, including lights.
Count
Returns the count of all items, including deleted ones.

## Methods (89)

Add(File3dmObject item)
Duplicates the object, then adds a copy of the object to the document.
Add(GeometryBase item, ObjectAttributes attributes)
Duplicates the object, then adds a copy of the object to the document.
Add(T item)
Adds an item.
AddAngularDimension(AngularDimension dimension, ObjectAttributes attributes)
Adds a angular dimension object to the 3dm file object table.
AddAngularDimension(AngularDimension dimension)
Adds a angular dimension object to the 3dm file object table.
AddArc(Arc arc,ObjectAttributes attributes)
Adds a curve object to the document representing an arc.
AddArc(Arc arc)
Adds a curve object to the document representing an arc.
AddBrep(Brep brep,ObjectAttributes attributes)
Adds a brep object to Rhino.
AddBrep(Brep brep)
Adds a brep object to Rhino.
AddCircle(Circle circle,ObjectAttributes attributes)
Adds a curve object to the document representing a circle.
AddCircle(Circle circle)
Adds a curve object to the document representing a circle.
AddClippingPlane(Plane plane,Double uMagnitude,Double vMagnitude, IEnumerable<Guid> clippedViewportIds,ObjectAttributes attributes)
Adds a clipping plane object to Rhino.
AddClippingPlane(Plane plane,Double uMagnitude,Double vMagnitude, IEnumerable<Guid> clippedViewportIds)
Adds a clipping plane object to Rhino.
AddClippingPlane(Plane plane,Double uMagnitude,Double vMagnitude,Guid clippedViewportId)
Adds a clipping plane object to Rhino.
AddCurve(Curve curve,ObjectAttributes attributes)
Adds a curve object to the table.
AddCurve(Curve curve)
Adds a curve object to the table.
AddEllipse(Ellipse ellipse,ObjectAttributes attributes)
Adds a curve object to the document representing an ellipse.
AddEllipse(Ellipse ellipse)
Adds a curve object to the document representing an ellipse.
AddExtrusion(Extrusion extrusion,ObjectAttributes attributes)
Adds an extrusion object to Rhino.
AddExtrusion(Extrusion extrusion)
Adds an extrusion object to Rhino.
AddHatch(Hatch hatch,ObjectAttributes attributes)
Adds a hatch to the document.
AddHatch(Hatch hatch)
Adds a hatch to the document.
AddInstanceObject(InstanceReferenceGeometry instanceReference, ObjectAttributes attributes)
Adds an instance reference geometry object to the table.
AddInstanceObject(InstanceReferenceGeometry instanceReference)
Adds an instance reference geometry object to the table.
AddInstanceObject(Int32 instanceDefinitionIndex, Transform instanceXform, ObjectAttributes attributes)
Adds an instance reference geometry object to the table.
AddInstanceObject(Int32 instanceDefinitionIndex, Transform instanceXform)
Adds an instance reference geometry object to the table.
AddLeader(IEnumerable<Point3d> points)
Adds an annotation leader to the document. This overload is only provided in the Rhino SDK.
AddLeader(Plane plane, IEnumerable<Point2d> points,ObjectAttributes attributes)
Adds an annotation leader to the document.
AddLeader(Plane plane, IEnumerable<Point2d> points)
Adds an annotation leader to the document.
AddLeader(String text, IEnumerable<Point3d> points)
Adds an annotation leader to the document. This overload is only provided in the Rhino SDK.
AddLeader(String text, Plane plane, IEnumerable<Point2d> points,ObjectAttributes attributes)
Adds an annotation leader to the document.
AddLeader(String text, Plane plane, IEnumerable<Point2d> points)
Adds an annotation leader to the document.
AddLine(Line line,ObjectAttributes attributes)
Adds a line object to Rhino.
AddLine(Line line)
Adds a line object to Rhino.
AddLine(Point3d from, Point3d to,ObjectAttributes attributes)
Adds a line object to Rhino.
AddLine(Point3d from, Point3d to)
Adds a line object to Rhino.
AddLinearDimension(LinearDimension dimension,ObjectAttributes attributes)
Adds a linear dimension to the 3dm file object table.
AddLinearDimension(LinearDimension dimension)
Adds a linear dimension to the 3dm file object table.
AddMesh(Mesh mesh,ObjectAttributes attributes)
Adds a mesh object to Rhino.
AddMesh(Mesh mesh)
Adds a mesh object to Rhino.
AddOrdinateDimension(OrdinateDimension dimension, ObjectAttributes attributes)
Adds an ordinate dimension object to the 3dm file object table.
AddOrdinateDimension(OrdinateDimension dimension)
Adds an ordinate dimension object to the 3dm file object table.
AddPoint(Point3d point,ObjectAttributes attributes)
Adds a point object to the document.
AddPoint(Point3d point)
Adds a point object to the table.
AddPoint(Point3f point,ObjectAttributes attributes)
Adds a point object to the document.
AddPoint(Point3f point)
Adds a point object to the document.
AddPoint(Double x,Double y,Double z)
Adds a point object to the table.
AddPointCloud(IEnumerable<Point3d> points,ObjectAttributes attributes)
Adds a point cloud object to the document.
AddPointCloud(IEnumerable<Point3d> points)
Adds a point cloud object to the document.
AddPointCloud(PointCloud cloud,ObjectAttributes attributes)
Adds a point cloud object to the document.
AddPointCloud(PointCloud cloud)
Adds a point cloud object to the document.
AddPoints(IEnumerable<Point3d> points,ObjectAttributes attributes)
Adds multiple points to the document.
AddPoints(IEnumerable<Point3d> points)
Adds multiple points to the document.
AddPoints(IEnumerable<Point3f> points,ObjectAttributes attributes)
Adds multiple points to the document.
AddPoints(IEnumerable<Point3f> points)
Adds multiple points to the document.
AddPolyline(IEnumerable<Point3d> points,ObjectAttributes attributes)
Adds a polyline object to Rhino.
AddPolyline(IEnumerable<Point3d> points)
Adds a polyline object to Rhino.
AddRadialDimension(RadialDimension dimension, ObjectAttributes attributes)
Adds a radial dimension object to the 3dm file object table.
AddRadialDimension(RadialDimension dimension)
Adds a radial dimension object to the 3dm file object table.
AddSphere(Sphere sphere,ObjectAttributes attributes)
Adds a surface object to the document representing a sphere.
AddSphere(Sphere sphere)
Adds a surface object to the document representing a sphere.
AddSubD(SubD subd,ObjectAttributes attributes)
Adds a SubD to the document
AddSubD(SubD subd)
Adds a SubD to the document
AddSurface(Surface surface,ObjectAttributes attributes)
Adds a surface object to Rhino.
AddSurface(Surface surface)
Adds a surface object to Rhino.
AddText(Text3d text3d,ObjectAttributes attributes)
Adds an annotation text object to the document.
AddText(Text3d text3d)
Adds an annotation text object to the document.
AddText(String text, Plane plane,Double height,String fontName,Boolean bold,Boolean italic,ObjectAttributes attributes)
Adds an annotation text object to the document.
AddText(String text, Plane plane,Double height,String fontName,Boolean bold,Boolean italic, TextJustification justification,ObjectAttributes attributes)
Adds an annotation text object to the document.
AddText(String text, Plane plane,Double height,String fontName,Boolean bold,Boolean italic, TextJustification justification)
Adds an annotation text object to the document.
AddText(String text, Plane plane,Double height,String fontName,Boolean bold,Boolean italic)
Adds an annotation text object to the document.
AddTextDot(TextDot dot,ObjectAttributes attributes)
Adds a text dot object to the table.
AddTextDot(TextDot dot)
Adds a text dot object to the table.
AddTextDot(String text, Point3d location,ObjectAttributes attributes)
Adds a text dot object to the table.
AddTextDot(String text, Point3d location)
Adds a text dot object to the table.
Clear()
Marks all items as deleted.
Delete(IEnumerable<Guid> objectIds)
Deletes a collection of objects from the document.
Delete(Guid objectId)
Deletes object from document.
Delete(Int32 index)
Flags a component as deleted.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Delete(T item)
Flags a component as deleted.
Dump()
Prepares a text dump of object table.
FindByGroup(Group group)
Finds all File3dmObject that are in a given group.
FindByLayer(Layer layer)
Finds all File3dmObject that are in a given layer.
FindByLayer(String layer)
Finds all File3dmObject that are in a given layer.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
GetBoundingBox()
Gets the bounding box containing every object in this table.
GetEnumerator()
Returns an enumerator that yields all objects in this document. Like in Rhino, this includes lights. Unlike in Rhino, however, all lights are returned in the end of the list.
GetEnumerator()
Returns the enumerator that yields all items.
