# ObjRef

ObjRef
ObjRef class
Represents a reference to a Rhino object.

### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (7)

ObjRef(Guid id, ComponentIndex ci)
Initializes a new object reference from a guid and component index. The component index is used to specify a "piece" of the geometry
ObjRef(Guid id)
Initializes a new object reference from a globally unique identifier ( <b>Guid</b> ).
ObjRef(ObjRef other)
Copy constructor
ObjRef(RhinoDoc doc, Guid id, ComponentIndex ci)
Initializes a new object reference from a guid and component index. The component index is used to specify a "piece" of the geometry
ObjRef(RhinoDoc doc, Guid id)
Initializes a new object reference from a globally unique identifier ( <b>Guid</b> ).
ObjRef(RhinoObject rhinoObject, PickContext pickContext)
Initialized a new object reference from a Rhino object and pick context
ObjRef(RhinoObject rhinoObject)
Initializes a new object reference from a Rhino object.

## Properties (4)

Document
Gets the document that owns this object reference.
GeometryComponentIndex
Gets the component index of the referenced (sub) geometry. Some objects have sub-objects that are valid pieces of geometry. For example, breps have edges and faces that are valid curves and surfaces. Each sub-object has a component index that is > 0. The parent geometry has a component index = -1.
ObjectId
Returns the id of the referenced Rhino object.
RuntimeSerialNumber
If > 0, then this is the value of a Rhino object's serial number field. The serial number is used instead of the pointer to prevent crashes in cases when the RhinoObject is deleted but an ObjRef continues to reference the Rhino object. The value of RuntimeSerialNumber is not saved in archives because it generally changes if you save and reload an archive.

## Methods (30)

Brep()
Gets the brep if this reference geometry is one.
ClippingPlaneSurface()
Gets the clipping plane surface if this reference targeted one.
Curve()
Gets the curve if this reference targeted one.
CurveParameter(Double parameter)
If the reference geometry is a curve or edge with a selection point, then this gets the parameter of the selection point.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
Edge()
Gets the edge if this reference geometry is one.
Face()
If the referenced geometry is a brep face, a brep with one face, or a surface, this returns the brep face.
Geometry()
Gets the geometry linked to the object targeted by this reference.
Hatch()
Gets the hatch if the referenced geometry is one.
InstanceDefinitionPart()
If sub-object selection is enabled and a piece of an instance reference is selected, this will return the selected piece.
Light()
Gets the light if the referenced geometry is one.
Mesh()
Gets the mesh if the referenced geometry is one.
Object()
Returns the referenced Rhino object.
Point()
Gets the point if the referenced geometry is one.
PointCloud()
Gets the point cloud if the referenced geometry is one.
SelectionMethod()
Gets the method used to select this object.
SelectionPoint()
If the object was selected by picking a point on it, then SelectionPoint() returns the point where the selection occurred, otherwise it returns Point3d.Unset.
SelectionView()
If the object was interactively selected in a particular viewport, then SelectionView() returns the view where the object was selected.
SelectionViewDetailSerialNumber()
If the object was interactively selected in a page space detail view, then SelectionViewDetailSerialNumber() returns the CRhinoObject serial number of the detail view object. Use SelectionView() to get the page view that contains the detail view object. If SelectionViewDetailSerialNumber() returns 0, then the selection did not happen in a detail view.
SetSelectionComponent(ComponentIndex componentIndex)
When an object is selected by picking a sub-object, SetSelectionComponent may be used to identify the sub-object.
SubD()
Gets the SubD if the referenced geometry is one.
SubDEdge()
Gets the SubDEdge if the referenced geometry is one.
SubDFace()
Gets the SubDFace if the referenced geometry is one.
SubDVertex()
Gets the SubDVertex if the referenced geometry is one.
Surface()
Gets the surface if the referenced geometry is one.
SurfaceParameter(Double u,Double v)
If the reference geometry is a surface, brep with one face, or surface edge with a selection point, then this gets the surface parameters of the selection point.
TextDot()
Gets the text dot if the referenced geometry is one.
TextEntity()
Gets the text entity if the referenced geometry is one.
Trim()
If the referenced geometry is an edge of a surface, this returns the associated brep trim.
