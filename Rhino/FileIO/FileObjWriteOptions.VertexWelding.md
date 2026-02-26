# FileObjWriteOptions.VertexWelding

FileObjWriteOptions.VertexWelding
FileObjWriteOptions.VertexWelding enum
Determines how/if vertexes of the mesh in Rhino will be modified in the output
The actual values of any vertex, normal or texture coordinate are not modified, this setting determines whether they are duplicated or merged.

### Derived Classes:

Namespace: Rhino.FileIO
Available since: 6.0
Values (3)
Normal = 0
Mesh is exported in existing state
Welded = 1
Mesh topology vertex indexing is used for the v in the OBJ output file normals and texture coordinates, if they exist, come from the mesh
Unwelded = 2
Each face gets it's own vertex, and normal and texture coordinates if they exist, in the output
