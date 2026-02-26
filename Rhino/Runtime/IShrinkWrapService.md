# IShrinkWrapService

IShrinkWrapService
IShrinkWrapService interface
Internal interface used by ShrinkWrap functions

### Derived Classes:

Namespace: Rhino.Runtime

## Methods (8)

ShrinkWrap(IEnumerable<GeometryBase> geometryBases, ShrinkWrapParameters parameters, MeshingParameters meshingParameters,CancellationToken cancellationToken)
Create a mesh from a collection of geometry base objects Null on error or incompatible settings
ShrinkWrap(IEnumerable<GeometryBase> geometryBases, ShrinkWrapParameters parameters, MeshingParameters meshingParameters)
Create a mesh from a collection of geometry base objects Null on error or incompatible settings
ShrinkWrap(IEnumerable<Mesh> meshes, ShrinkWrapParameters parameters,CancellationToken cancellationToken)
Create mesh from input meshes. Null on error or incompatible settings
ShrinkWrap(IEnumerable<Mesh> meshes, ShrinkWrapParameters parameters)
Create mesh from input meshes. Null on error or incompatible settings
ShrinkWrap(Mesh mesh, ShrinkWrapParameters parameters,CancellationToken cancellationToken)
Create a shrinkwrap from a single mesh Null on error or incompatible settings
ShrinkWrap(Mesh mesh, ShrinkWrapParameters parameters)
Create a shrinkwrap from a single mesh Null on error or incompatible settings
ShrinkWrap(PointCloud pointCloud, ShrinkWrapParameters parameters,CancellationToken cancellationToken)
Create mesh from point cloud input. Null on error or incompatible settings
ShrinkWrap(PointCloud pointCloud, ShrinkWrapParameters parameters)
Create mesh from point cloud input. Null on error or incompatible settings
