# StdVectorOfSharedPtrToMesh

StdVectorOfSharedPtrToMesh
StdVectorOfSharedPtrToMesh class
Represents a wrapper to an unmanaged array of mesh pointers. Wrapper for a C++ ON_SimpleArray of ON_Mesh* or constant ON_Mesh*. If you are not writing C++ code then this class is not for you.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

StdVectorOfSharedPtrToMesh()
Initializes a new <b>StdVectorOfSharedPtrToMesh</b> instance.

## Properties (1)

Count
Gets the amount of meshes in this array.

## Methods (6)

Add(Mesh mesh,Boolean asConst)
Adds a mesh to the list.
ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToNonConstArray()
Copies the unmanaged array to a managed counterpart.
