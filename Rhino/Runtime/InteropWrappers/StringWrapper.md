# StringWrapper

StringWrapper
StringWrapper class
Represents a wrapper to an unmanaged OpenNurbs string. Wraps a C++ ON_wString*.

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (2)

StringWrapper()
Initializes a new empty unmanaged string (ON_wString*).
StringWrapper(string s)
Initializes a new unmanaged string with an initial value. The string s can be null.

## Properties (2)

ConstPointer
Gets the constant pointer (constant ON_wString*).
NonConstPointer
Gets the non-constant pointer (ON_wString*).

## Methods (5)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
GetStringFromPointer(IntPtr pConstON_wString)
Get string from an ON_wString*
SetString(String s)
Set contents of this string.
SetStringOnPointer(IntPtr pON_wString,String s)
Set contents of an ON_wString*
ToString()
Returns the string contents of this wrapper.
