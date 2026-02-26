# IAssemblyRestrictedObject

IAssemblyRestrictedObject
IAssemblyRestrictedObject interface
A class that implements this interface signals its clients that its instances can only be modified by certain assemblies. This is useful in cases where only certain assemblies should be able to modify an object. The actual members of an instance that are restricted are left to the discretion of the instance's class, and should be documented.

### Derived Classes:

Namespace: Rhino.Runtime.Notifications

## Methods (1)

Editable()
Determines whether an assembly can modify the instance.
