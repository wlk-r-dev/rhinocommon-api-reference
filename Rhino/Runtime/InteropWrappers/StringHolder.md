# StringHolder

StringHolder
StringHolder class
This class is used to pass strings back and forth between managed and unmanaged code. This should not be needed by plug-ins. If you are just dealing with an ON_wString*, use

### Derived Classes:

Namespace: Rhino.Runtime.InteropWrappers

## Constructors (1)

StringHolder()
Constructor

## Methods (7)

ConstPointer()
C++ pointer used to access the ON_wString, managed plug-ins should never need this.
Dispose()
IDispose implementation
Dispose(Boolean disposing)
Called by Dispose and finalizer
GetString(IntPtr pStringHolder)
Gets managed string from unmanaged ON_wString pointer.
NonConstPointer()
C++ pointer used to access the ON_wString, managed plug-ins should never need this.
ToString()
Marshals unmanaged ON_wString to a managed .NET string
ToStringSafe()
Marshals unmanaged ON_wString to a managed .NET string and never returns null.
