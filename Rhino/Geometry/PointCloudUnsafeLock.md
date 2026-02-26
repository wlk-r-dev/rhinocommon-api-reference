# PointCloudUnsafeLock

PointCloudUnsafeLock
PointCloudUnsafeLock class
Permits access to the underlying PointCloud raw data structures in an unsafe way.
This lock object needs to be disposed before using the PointCloud in other calculations and this can be achieved with the using keyword (Using in VB.Net).

### Derived Classes:

Namespace: Rhino.Geometry

## Methods (5)

ColorArray(Int32 length)
Retrieves a pointer to the raw array of colors, which are represented as 32-bit integers in ARGB format, or None if none is available.
NormalArray(Int32 length)
Retrieves a pointer to the raw array of point normals, or None if none is available.
PointArray(Int32 length)
Retrieves a pointer to the raw point array, which uses coordinates defined with double precision floating point numbers, or None if none is available.
Release()
Releases the lock and updates the underlying unmanaged data structures.
ValueArray(Int32 length)
Retrieves a pointer to the raw array of point values, or None if none is available.
