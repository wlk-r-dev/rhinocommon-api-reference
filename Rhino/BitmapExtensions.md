# BitmapExtensions

Rhino
/
BitmapExtensions
BitmapExtensions class
Rhino specific extension methods for System.Drawing.Bitmap

### Derived Classes:

Namespace: Rhino

## Constructors (1)

BitmapExtensions()
Initializes a new instance of the BitmapExtensions class

## Methods (3)

BitmapAsTextureFileReference(Bitmap bitmap,UInt32 crc)
Inserts bitmap into Rhino's texture manager and returns a FileReference.
ConvertToNormalMap(Bitmap bitmap,Boolean bLossyCompressionSource,Boolean bPositiveZComponent)
Use this function to convert a System.Drawing.Bitmap from a bump to a normal texture
IsNormalMap(Bitmap bitmap,Boolean bLossyCompressionSource,Boolean bPositiveZComponent)
Call this method to see if the DIB appears to be a normal map.
