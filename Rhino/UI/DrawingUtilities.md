# DrawingUtilities

DrawingUtilities
DrawingUtilities class
RhinoCommon Drawing Utilities

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

DrawingUtilities()
Initializes a new instance of the DrawingUtilities class

## Methods (18)

BitmapFromIconResource(String resourceName, Size bitmapSize,Assembly assembly)
Load a Icon from an embedded resource and convert it to a bitmap of the specified size. Will look for a icon image that is greater than or equal to the requested size, if all images are less than the requested size the largest image will be used.
BitmapFromIconResource(String resourceName,Assembly assembly)
Load a Icon from an embedded resource and convert it to a bitmap of the specified size. Will look for a icon image that is greater than or equal to the requested size, if all images are less than the requested size the largest image will be used.
BitmapFromSvg(String svg,Int32 width,Int32 height,Boolean adjustForDarkMode)
Create bitmap of a given size from an svg string
BitmapFromSvg(String svg,Int32 width,Int32 height)
Create bitmap of a given size from an svg string
CreateCurvePreviewGeometry(Curve curve,Linetype linetype,Int32 width,Int32 height)
Create a series of closed polyline loops representing a curve and a linetype combination.
CreateMeshPreviewImage(IEnumerable<Mesh> meshes, IEnumerable<Color> colors, Size size)
Creates a preview image of one or more meshes.
CreateMeshPreviewImage(Mesh mesh, Color color, Size size)
Creates a preview image of a mesh.
CreateMeshPreviewImage(RhinoDoc doc, IEnumerable<Mesh> meshes, IEnumerable<Color> colors, Size size)
Creates a preview image of one or more meshes.
DarkModeConvertPixel(Byte r,Byte g,Byte b)
Attempt to adjust pixels to an image that works for dark mode
DarkModeConvertPixels(Byte[] rgbaBytes)
Attempt to adjust pixels to an image that works for dark mode
IconFromResource(String resourceName, Size size,Assembly assembly)
Load a Icon from an embedded resource.
IconFromResource(String resourceName,Assembly assembly)
Load a Icon from an embedded resource.
ImageFromResource(String resourceName,Assembly assembly)
Load a Image from an embedded resource.
LoadBitmapWithScaleDown(String iconName,Int32 sizeDesired,Assembly assembly)
Loads an icon from an embedded resource and converts it to a bitmap. If the icon is not a standard size, this function scales down a larger image.
LoadIconWithScaleDown(String iconName,Int32 sizeDesired,Assembly assembly)
Loads an icon from an embedded resource. If the icon is not a standard size, this function scales down a larger image.
MakeArgb(Byte a,Byte r,Byte g,Byte b)
PixelsFromSvg(String svg,Int32 width,Int32 height,Boolean premultiplyAlpha, Color backgroundColor)
Get array of bytes that represent RGBA values for an image of a given size created from SVG
SvgToRhinoDibIntPtr(String svg,Int32 width,Int32 height,Boolean adjustForDarkMode,IntPtr pRhinoDib)
Create bitmap of a given size from an svg string
