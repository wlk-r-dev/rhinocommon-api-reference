# FileObjWriteOptions.NGons

FileObjWriteOptions.NGons
FileObjWriteOptions.NGons enum

### Derived Classes:

Namespace: Rhino.FileIO
Available since: 7.0
Values (3)
None = 0
Ngons will not be created, nor will they be exported if they already exist
Preserve = 1
If ngons already exist, they will be used as is, no ngons will be created
Create = 2
Ngons will be created, if possible, by calling Mesh.Ngons.AddPlanarNgons
