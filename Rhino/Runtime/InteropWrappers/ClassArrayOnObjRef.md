# ClassArrayOnObjRef

ClassArrayOnObjRef
ClassArrayOnObjRef class
Represents a wrapper to an unmanaged "array" (list) of ON_ObjRef instances. Wrapper for a C++ ON_ClassArray of ON_ObjRef

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

ClassArrayOnObjRef()
Initializes a new <b>ClassArrayOnObjRef</b> instance.
ClassArrayOnObjRef(IEnumerable<ObjRef> objrefs)
Initializes a new instances from a set of ObjRefs

## Properties (1)

Count
Gets the number of ObjRef instances in this array.

## Methods (6)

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
ToNonConstArray(RhinoDoc doc)
Copies the unmanaged array to a managed counterpart.
