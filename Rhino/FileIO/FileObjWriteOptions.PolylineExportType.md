# FileObjWriteOptions.PolylineExportType

FileObjWriteOptions.PolylineExportType
FileObjWriteOptions.PolylineExportType enum
Determines how polylines will be written to the file

### Derived Classes:

Namespace: Rhino.FileIO
Available since: 8.0
Values (3)
Bspline = 0
Polyline is exported as a degree 1 Bspline (this has been the historical method)
Single = 1
Polyline is exported as a single OBJ "l" object with multiple indices to "v" objects
Multiple = 2
Polyline is exported as multiple OBJ "l" objects, each with 2 indices to "v" objects
