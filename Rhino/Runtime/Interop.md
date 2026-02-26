# Interop

Interop
Interop class
Contains static methods to marshal objects between RhinoCommon and legacy Rhino_DotNet or C++.

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

Interop()
Initializes a new instance of the Interop class

## Methods (31)

CommandLineOptionFromNativePointer(IntPtr ptrCommandLineOption)
Create a command line option for a native pointer. Do not hold onto this class as it does not control the lifetime of the underlying pointer
CreateFromNativePointer(IntPtr pGeometry)
Constructs a RhinoCommon Geometry class from a given ON_Geomety*. The ON_Geometry* must be declared on the heap and its lifetime becomes controlled by RhinoCommon.
FileReadOptionsConstPointer(FileReadOptions options)
Returns the underlying const CRhinoFileReadOptions* for a Rhino.FileIO.FileReadOptions object. You should only be interested in using this function if you are writing C++ code.
FileWriteOptionsConstPointer(FileWriteOptions options)
Returns the underlying const CRhinoFileWriteOptions* for a Rhino.FileIO.FileWriteOptions object. You should only be interested in using this function if you are writing C++ code.
FontFromPointer(IntPtr ptrManagedFont)
Create managed Font from native ON_Font*
FromOnBrep(Object source)
Copies a Rhino_DotNet brep to a RhinoCommon brep class.
FromOnCurve(Object source)
Copies a Rhino_DotNet curve to a RhinoCommon curve class.
FromOnMesh(Object source)
Copies a Rhino_DotNet mesh to a RhinoCommon mesh class.
FromOnSurface(Object source)
Copies a Rhino_DotNet surface to a RhinoCommon Surface class.
NativeGeometryConstPointer(GeometryBase geometry)
Returns the underlying const ON_Geometry* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.
NativeGeometryNonConstPointer(GeometryBase geometry)
Returns the underlying non-const ON_Geometry* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.
NativeNonConstPointer(DisplayPipeline pipeline)
Get CRhinoDisplayPipeline* for a DisplayPipeline instance
NativeNonConstPointer(RhinoViewport viewport)
Get CRhinoViewport* from a RhinoViewport instance
NativeNonConstPointer(ViewCaptureSettings settings)
Get a CRhinoPrintInfo* for a given ViewCaptureSettings class
NativeNonConstPointer(ViewportInfo viewport)
Get ON_Viewport* from a ViewportInfo instance
NativeNonConstPointer(GetPoint getPoint)
Get CRhinoGetPoint* from a GetPoint instance
NativeRhinoDocPointer(RhinoDoc doc)
Gets the C++ CRhinoDoc* for a given RhinoCommon RhinoDoc class.
NSFontFromFont(Font font,Double pointSize)
Get native NSFont* from a Rhino Font. Only works on Mac
NSFontFromFont(Font font)
Get native NSFont* from a Rhino Font. Only works on Mac
PlugInPointer(PlugIn plugin)
Gets a C++ plug-in pointer for a given RhinoCommon plug-in.
This is a Rhino SDK function.
RhinoObjectConstPointer(RhinoObject rhinoObject)
Returns the underlying const CRhinoObject* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.
RhinoObjectFromPointer(IntPtr pRhinoObject)
Constructs a RhinoCommon Rhino object from an unmanaged C++ RhinoObject pointer.
ToIRhinoViewport(RhinoViewport source)
Convert a Rhino.Display.Viewport to an RMA.Rhino.IRhinoViewport.
ToOnBrep(Brep source)
Constructs a Rhino_DotNet OnBrep that is a copy of a given brep.
ToOnCurve(Curve source)
Constructs a Rhino_DotNet OnCurve that is a copy of a given curve.
ToOnMesh(Mesh source)
Constructs a Rhino_DotNet OnMesh that is a copy of a given mesh.
ToOnSurface(Surface source)
Constructs a Rhino_DotNet OnSurface that is a copy of a given curve.
ToOnXform(Transform source)
Constructs a Rhino_DotNet OnXform from a given RhinoCommon Transform.
TryCopyFromOnArc(Object source,Arc destination)
Attempts to copy the contents of a RMA.OpenNURBS.OnArc to a Rhino.Geometry.Arc.
TryCopyToOnArc(Arc source,Object destination)
Attempts to copy the contents of a Rhino.Geometry.Arc to a RMA.OpenNURBS.OnArc.
ViewCaptureFromPointer(IntPtr ptrViewCapture)
Create a ViewCaptureSettings class from a native const CRhinoPrintInfo* The pointer values are copied
