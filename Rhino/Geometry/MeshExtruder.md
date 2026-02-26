# MeshExtruder

MeshExtruder
MeshExtruder class
Extrudes a mesh and provides preview

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

MeshExtruder(Mesh inputMesh, IEnumerable<ComponentIndex> componentIndices)
Construct object to extrude given mesh faces, edges and ngons.

## Properties (8)

EdgeBasedUVN
Edge based UVN defines UVN directions according to boundary edge directions
FaceDirectionMode
Face direction mode determines how faces are oriented
KeepOriginalFaces
Whether or not to keep original faces.
PreviewLines
Gets Line objects to preview extruded mesh.
SurfaceParameterMode
Mode for creating surface parameters for extruded areas
TextureCoordinateMode
Mode for creating texture coordinates for extruded areas
Transform
Transform of extrusion
UVN
Whether or not to perform extrude in UVN basis.

## Methods (4)

Dispose()
Dispose of this object and any unmanaged memory associated with it.
ExtrudedMesh(out Mesh extrudedMeshOut, out List<ComponentIndex> componentIndicesOut)
Creates new extruded mesh. Returns True if any edges or faces were extruded.
ExtrudedMesh(out Mesh extrudedMeshOut)
Creates new extruded mesh. Returns True if any edges or faces were extruded.
GetWallFaces()
Return list of faces that were added to connect transformed edges/faces to non-transformed edges/faces.
