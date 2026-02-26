# ClassArrayObjRef

ClassArrayObjRef
ClassArrayObjRef class
Represents a wrapper to an unmanaged "array" (list) of CRhinoObjRef instances. Wrapper for a C++ ON_ClassArray of CRhinoObjRef

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (3)

ClassArrayObjRef()
Initializes a new <b>ClassArrayObjRef</b> instance.
ClassArrayObjRef(IEnumerable<ObjRef> objrefs)
Initializes a new instances from a set of ObjRefs
ClassArrayObjRef(IntPtr ptr, bool deleteOnDispose)
Construct from a pointer

## Properties (1)

Count
Gets the number of CRhinoObjRef instances in this array.

## Methods (5)

Add(ObjRef objref)
Adds an ObjRef to the list.
ConstPointer()
Gets the constant (immutable) pointer of this array.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
NonConstPointer()
Gets the non-constant pointer (for modification) of this array.
ToNonConstArray()
Copies the unmanaged array to a managed counterpart.
