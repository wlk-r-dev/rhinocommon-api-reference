# File3dmWriteOptions

File3dmWriteOptions
File3dmWriteOptions class
Options used by File3dm.Write

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

File3dmWriteOptions()
Initializes properties to defaults.

## Properties (4)

SaveAnalysisMeshes
Include analysis meshes in the file. Default is true
SaveRenderMeshes
Include Render meshes in the file. Default is true
SaveUserData
Include custom user data in the file. Default is true
Version
File version. Default is major version number of this assembly version.
Must be in range [2; current version].
Alternatively, 0 is a placeholder for the last valid version.
Rhino can read its current version, plus earlier file versions except 1.
Use latest version when possible.

## Methods (2)

EnableAnalysisMeshes(ObjectType objectType,Boolean enable)
Activates saving of analysis meshes for specific types of objects. If you do not specify the state for an object type, its default is used. Currently SubD mesh saving is disabled by default, while Brep and Extrusion is enabled.
EnableRenderMeshes(ObjectType objectType,Boolean enable)
Activates saving of render meshes for specific types of objects. If you do not specify the state for an object type, its default is used. Specifically, currently SubD mesh saving is disabled by default, while Brep and Extrusion is on.
