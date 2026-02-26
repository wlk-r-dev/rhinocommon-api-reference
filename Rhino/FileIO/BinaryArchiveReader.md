# BinaryArchiveReader

BinaryArchiveReader
BinaryArchiveReader class
Represents an entity that is capable of reading a binary archive and instantiating strongly-typed objects.

### Derived Classes:

Namespace: Rhino.FileIO

## Properties (3)

Archive3dmVersion
If a 3dm archive is being read or written, then this is the version of the 3dm archive format (1, 2, 3, 4 or 5). 0 a 3dm archive is not being read/written 1 a version 1 3dm archive is being read/written 2 a version 2 3dm archive is being read/written 3 a version 3 3dm archive is being read/written 4 a version 4 3dm archive is being read/written 5 an old version 5 3dm archive is being read 50 a version 5 3dm archive is being read/written.
CurrentPosition
current offset (in bytes) into archive ( like ftell() )
ReadErrorOccured
Gets or sets whether en error occurred during reading.

## Methods (63)

AtEnd()
True if at end of a file
BeginRead3dmChunk(UInt32 typeCode,Int64 value)
Begins reading a chunk that must be in the archive at this location.
BeginRead3dmChunk(UInt32 expectedTypeCode,Int32 majorVersion,Int32 minorVersion)
Begins reading a chunk that must be in the archive at this location.
Dump3dmChunk(TextLog log)
Function for studying contents of a file. The primary use is as an aid to help dig through files that have been damaged (bad disks, transmission errors, etc.) If an error is found, a line that begins with the word "ERROR" is printed.
EnableCRCCalculation(Boolean enable)
Expert user function to control CRC calculation while reading and writing. Typically this is used when seeking around and reading/writing information in non-serial order.
EndRead3dmChunk(Boolean suppressPartiallyReadChunkWarning)
Calling this will skip rest of stuff in chunk if it was only partially read.
Read3dmChunkVersion(Int32 major,Int32 minor)
A chunk version is a single byte that encodes a major.minor version number. Useful when creating I/O code for 3dm chunks that may change in the future. Increment the minor version number if new information is added to the end of the chunk. Increment the major version if the format of the chunk changes in some other way.
Read3dmStartSection(Int32 version,String comment)
ReadBool()
Reads a <b>bool</b> from the archive.
ReadBoolArray()
Reads an array of <b>bool</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadBoundingBox()
Reads a <b>Rhino.Geometry.BoundingBox</b> from the archive.
ReadByte()
Reads a <b>byte</b> from the archive.
ReadByteArray()
Reads an array of <b>byte</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadCheckSum()
Reads a legacy ON_CheckSum, only provided to read data chunks from old V5 files, the CheckSum read is discarded
ReadColor()
Reads a <b>System.Drawing.Color</b> from the archive.
ReadCompressedBuffer()
Reads an array of compressed <b>byte</b> information from the archive and uncompresses it.
An array is returned even if the input was another enumerable type.
ReadDictionary()
Reads a complete <b>Rhino.Collections.ArchivableDictionary</b> from the archive.
ReadDouble()
Reads a <b>double</b> from the archive.
ReadDoubleArray()
Reads an array of <b>double</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadFont()
Reads a <b>System.Drawing.Font</b> from the archive.
ReadGeometry()
Reads a <b>Rhino.Geometry.GeometryBase</b> -derived object from the archive.
The class is abstract.
ReadGeometryArray()
ReadGuid()
Reads a <b>Guid</b> from the archive.
ReadGuidArray()
Reads an array of <b>Guid</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadInt()
Reads a <b>int</b> from the archive.
ReadInt64()
Reads a <b>long</b> from the archive.
ReadIntArray()
Reads an array of <b>int</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadInterval()
Reads a <b>Rhino.Geometry.Interval</b> from the archive.
ReadLine()
Reads a <b>Rhino.Geometry.Line</b> from the archive.
ReadMeshingParameters()
Reads a <b>Rhino.Geometry.MeshingParameters</b> from the archive.
ReadObjRef()
Reads a <b>Rhino.DocObjects.ObjRef</b> from the archive
ReadObjRefArray()
Reads an array of <b>double</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadPlane()
Reads a <b>Rhino.Geometry.Plane</b> from the archive.
ReadPoint()
Reads a <b>System.Drawing.Point</b> from the archive.
ReadPoint2d()
Reads a <b>Rhino.Geometry.Point2d</b> from the archive.
ReadPoint3d()
Reads a <b>Rhino.Geometry.Point3d</b> from the archive.
ReadPoint3f()
Reads a <b>Rhino.Geometry.Point3f</b> from the archive.
ReadPoint4d()
Reads a <b>Rhino.Geometry.Point4d</b> from the archive.
ReadPointF()
Reads a <b>System.Drawing.PointF</b> from the archive.
ReadRay3d()
Reads a <b>Rhino.Geometry.Ray3d</b> from the archive.
ReadRectangle()
Reads a <b>System.Drawing.Rectangle</b> from the archive.
ReadRectangleF()
Reads a <b>System.Drawing.RectangleF</b> from the archive.
ReadRenderSettings()
Reads a <b>Rhino.Render.RenderSettings</b> -derived object from the archive.
ReadSByte()
Reads a <b>sbyte</b> from the archive.
ReadSByteArray()
Reads an array of <b>sbyte</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadShort()
Reads a <b>short</b> from the archive.
ReadShortArray()
Reads an array of <b>short</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadSingle()
Reads a <b>float</b> from the archive.
ReadSingleArray()
Reads an array of <b>float</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadSize()
Reads a <b>System.Drawing.Size</b> from the archive.
ReadSizeF()
Reads a <b>System.Drawing.SizeF</b> from the archive.
ReadString()
Reads a <b>string</b> from the archive.
ReadStringArray()
Reads an array of <b>string</b> from the archive.
An array is returned even if the input was another enumerable type.
ReadTransform()
Reads a <b>Rhino.Geometry.Transform</b> from the archive.
ReadUInt()
Reads a <b>uint</b> from the archive.
ReadUShort()
Reads a <b>ushort</b> from the archive.
ReadUtf8String()
Reads a <b>string</b> from the archive.
ReadVector2d()
Reads a <b>Rhino.Geometry.Vector2d</b> from the archive.
ReadVector3d()
Reads a <b>Rhino.Geometry.Vector3d</b> from the archive.
ReadVector3f()
Reads a <b>Rhino.Geometry.Vector3f</b> from the archive.
SeekFromCurrentPosition(Int64 byteOffset)
seek from current position ( like fseek( ,SEEK_CUR) )
SeekFromCurrentPosition(UInt64 byteOffset,Boolean forward)
seek from current position ( like fseek( ,SEEK_CUR) )
SeekFromStart(UInt64 byteOffset)
seek from start position ( like fseek( ,SEEK_SET) )
