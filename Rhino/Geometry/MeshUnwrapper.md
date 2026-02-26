# MeshUnwrapper

MeshUnwrapper
MeshUnwrapper class
Unwraps meshes and stores the result in their texture coordinates

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (2)

MeshUnwrapper(IEnumerable<Mesh> meshes)
Creates a mesh unwrapper for a set of meshes
MeshUnwrapper(Mesh mesh)
Creates a mesh unwrapper for a single mesh

## Properties (1)

SymmetryPlane
Symmetry plane. Unwrapper tries to keep unwrap result symmetric to this plane.

## Methods (2)

Dispose()
Dispose of this object and any unmanaged memory associated with it.
Unwrap(MeshUnwrapMethod method)
Unwraps the meshes passed in as constructor arguments and stores the results in texture coordinates.
