# BinaryArchiveWriter

BinaryArchiveWriter
BinaryArchiveWriter class
Represents an entity that is able to write data to an archive.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (2)

Archive3dmVersion
If a 3dm archive is being read or written, then this is the version of the 3dm archive format (1, 2, 3, 4 or 5). 0 a 3dm archive is not being read/written 1 a version 1 3dm archive is being read/written 2 a version 2 3dm archive is being read/written 3 a version 3 3dm archive is being read/written 4 a version 4 3dm archive is being read/written 5 an old version 5 3dm archive is being read 50 a version 5 3dm archive is being read/written.
WriteErrorOccured
Gets or sets whether an error occurred.

## Methods (57)

BeginWrite3dmChunk(UInt32 typecode,Int32 majorVersion,Int32 minorVersion)
Begins writing a chunk
BeginWrite3dmChunk(UInt32 typecode,Int64 value)
Begins writing a chunk
EnableCRCCalculation(Boolean enable)
Expert user function to control CRC calculation while reading and writing. Typically this is used when seeking around and reading/writing information in non-serial order.
EndWrite3dmChunk()
updates length in chunk header
Write3dmChunkVersion(Int32 major,Int32 minor)
A chunk version is a single byte that encodes a major.minor version number. Useful when creating I/O code for 3dm chunks that may change in the future. Increment the minor version number if new information is added to the end of the chunk. Increment the major version if the format of the chunk changes in some other way.
WriteBool(Boolean value)
Writes a <b>bool</b> value to the archive.
WriteBoolArray(IEnumerable<bool> value)
Writes a list, an array, or any enumerable of <b>bool</b> to the archive.
The return will always be an array.
WriteBoundingBox(BoundingBox value)
Writes a <b>Rhino.Geometry.BoundingBox</b> value to the archive.
WriteByte(Byte value)
Writes a <b>byte</b> value to the archive.
WriteByteArray(IEnumerable<byte> value)
Writes a list, an array, or any enumerable of <b>byte</b> to the archive.
The return will always be an array.
WriteColor(Color value)
Writes a <b>System.Drawing.Color</b> value to the archive.
WriteCompressedBuffer(IEnumerable<byte> value)
Writes a list, an array, or any enumerable of <b>byte</b> to the archive as a compressed buffer.
The return will always be an array.
WriteDictionary(ArchivableDictionary dictionary)
Delivers the complete content of a dictionary to the archive.
WriteDouble(Double value)
Writes a <b>double</b> value to the archive.
WriteDoubleArray(IEnumerable<double> value)
Writes a list, an array, or any enumerable of <b>double</b> to the archive.
The return will always be an array.
WriteEmptyCheckSum()
Reads a legacy ON_CheckSum, only provided to read data chunks from old V5 files, the CheckSum read is discarded
WriteFont(Font value)
Writes a <b>System.Drawing.Font</b> value to the archive.
WriteGeometry(GeometryBase value)
Writes a <b>Rhino.Geometry.GeometryBase</b> value to the archive.
WriteGeometryArray(IEnumerable<GeometryBase> geometry)
WriteGuid(Guid value)
Writes a <b>Guid</b> value to the archive.
WriteGuidArray(IEnumerable<Guid> value)
Writes a list, an array, or any enumerable of <b>Guid</b> to the archive.
The return will always be an array.
WriteInt(Int32 value)
Writes a <b>int</b> value to the archive.
WriteInt64(Int64 value)
Writes a <b>Int64</b> value to the archive.
WriteIntArray(IEnumerable<int> value)
Writes a list, an array, or any enumerable of <b>int</b> to the archive.
The return will always be an array.
WriteInterval(Interval value)
Writes a <b>Rhino.Geometry.Interval</b> value to the archive.
WriteLine(Line value)
Writes a <b>Rhino.Geometry.Line</b> value to the archive.
WriteMeshingParameters(MeshingParameters value)
Writes a <b>Rhino.Geometry.MeshingParameters</b> value to the archive.
WriteObjRef(ObjRef objref)
Writes a <b>Rhino.DocObjects.ObjRef</b> to the archive
WriteObjRefArray(IEnumerable<ObjRef> objrefs)
Writes a list, an array, or any enumerable of <b>Rhino.DocObjects.ObjRef</b> to the archive.
The return will always be an array.
WritePlane(Plane value)
Writes a <b>Rhino.Geometry.Plane</b> value to the archive.
WritePoint(Point value)
Writes a <b>System.Drawing.Point</b> value to the archive.
WritePoint2d(Point2d value)
Writes a <b>Rhino.Geometry.Point2d</b> value to the archive.
WritePoint3d(Point3d value)
Writes a <b>Rhino.Geometry.Point3d</b> value to the archive.
WritePoint3f(Point3f value)
Writes a <b>Rhino.Geometry.Point3f</b> value to the archive.
WritePoint4d(Point4d value)
Writes a <b>Rhino.Geometry.Point4d</b> value to the archive.
WritePointF(PointF value)
Writes a <b>System.Drawing.PointF</b> value to the archive.
WriteRay3d(Ray3d value)
Writes a <b>Rhino.Geometry.Ray3d</b> value to the archive.
WriteRectangle(Rectangle value)
Writes a <b>System.Drawing.Rectangle</b> value to the archive.
WriteRectangleF(RectangleF value)
Writes a <b>System.Drawing.RectangleF</b> value to the archive.
WriteRenderSettings(RenderSettings value)
Writes a <b>Rhino.Render.RenderSettings</b> value to the archive.
WriteSByte(SByte value)
Writes a <b>sbyte</b> value to the archive.
WriteSByteArray(IEnumerable<sbyte> value)
Writes a list, an array, or any enumerable of <b>sbyte</b> to the archive.
The return will always be an array.
WriteShort(Int16 value)
Writes a <b>short</b> value to the archive.
WriteShortArray(IEnumerable<short> value)
Writes a list, an array, or any enumerable of <b>short</b> to the archive.
The return will always be an array.
WriteSingle(Single value)
Writes a <b>float</b> value to the archive.
WriteSingleArray(IEnumerable<float> value)
Writes a list, an array, or any enumerable of <b>float</b> to the archive.
The return will always be an array.
WriteSize(Size value)
Writes a <b>System.Drawing.Size</b> value to the archive.
WriteSizeF(SizeF value)
Writes a <b>System.Drawing.SizeF</b> value to the archive.
WriteString(String value)
Writes a <b>string</b> value to the archive.
WriteStringArray(IEnumerable<string> value)
Writes a list, an array, or any enumerable of <b>string</b> to the archive.
The return will always be an array.
WriteTransform(Transform value)
Writes a <b>Rhino.Geometry.Transform</b> value to the archive.
WriteUInt(UInt32 value)
Writes a <b>uint</b> value to the archive.
WriteUShort(UInt16 value)
Writes a <b>ushort</b> value to the archive.
WriteUtf8String(String value)
Writes a <b>string</b> value to the archive.
WriteVector2d(Vector2d value)
Writes a <b>Rhino.Geometry.Vector2d</b> value to the archive.
WriteVector3d(Vector3d value)
Writes a <b>Rhino.Geometry.Vector3d</b> value to the archive.
WriteVector3f(Vector3f value)
Writes a <b>Rhino.Geometry.Vector3f</b> value to the archive.
