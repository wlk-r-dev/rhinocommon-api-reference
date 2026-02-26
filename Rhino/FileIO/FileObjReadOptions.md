# FileObjReadOptions

FileObjReadOptions
FileObjReadOptions class
Options used when reading an obj file.

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FileObjReadOptions(FileReadOptions readOptions)

## Properties (8)

DisplayColorFromObjMaterial
Determines whether textures are read from the .mtl file, if it exists.
IgnoreTextures
Determines whether textures are read from the .mtl file, if it exists.
MapYtoZ
Setting to transform OBJ's Y axis to Rhino's Z axis
MorphTargetOnly
TODO
ReverseGroupOrder
Determines how groups/layers are nested when reading an obj file. Left to Right (default = false) or Right to Left (true)
Split32BitTextures
UseObjGroupsAs
UseObjObjectsAs

## Methods (1)

GetTransform()
Calculates the YToZ transform.

## Fields (1)

ReadOptions
Rhino's FileReadOptions passed into ReadFile
