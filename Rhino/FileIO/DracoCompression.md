# DracoCompression

DracoCompression
DracoCompression class
Google Draco compression for mesh and point cloud data

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

DracoCompression()
Initializes a new instance of the DracoCompression class

## Properties (4)

NormalAttributePosition
The attribute position for normals when compressed
TextureCoordinatesAttributePosition
The attribute position for texture coordinates when compressed
VertexAttributePosition
The attribute position for vertices when compressed
VertexColorAttributePosition
The attribute position for vertex colors when compressed

## Methods (11)

Compress(Mesh mesh, DracoCompressionOptions options)
Compress a mesh
Compress(Mesh mesh)
Compress a mesh using default compression options.
Compress(PointCloud pointCloud, DracoCompressionOptions options)
Compress a point cloud
Compress(PointCloud pointCloud)
Compress a point cloud
DecompressBase64String(String encoded)
Decompress base64 encoded version of Draco data into either a mesh or point cloud
DecompressByteArray(Byte[] bytes)
Decompress data into either a mesh or point cloud.
DecompressFile(String path)
Read compressed data from disk and decompress to RhinoCommon geometry
Dispose()
Actively reclaims unmanaged resources that this instance uses.
ToBase64String()
Convert byte array of Draco compressed data into a base64 encoded string
ToByteArray()
Gets the Draco compressed data as a byte array
Write(String path)
Write the compressed data to disk
