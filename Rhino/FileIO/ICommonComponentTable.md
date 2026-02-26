# ICommonComponentTable

ICommonComponentTable
ICommonComponentTable interface
Provides methods to use all File3dm and RhinoDoc tables under the same contract. Do not derive from this interface. This is to ensure all tables can be used with the same method list.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (1)

ComponentType
Returns the model component type the table handles.

## Methods (2)

FindId(Guid id)
Retrieves an object based on ID. You should prefer ID search over Index search.
FindNameHash(NameHash nameHash)
Retrieves an object based on Name.
