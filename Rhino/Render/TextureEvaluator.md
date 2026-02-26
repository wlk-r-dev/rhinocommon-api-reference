# TextureEvaluator

TextureEvaluator
TextureEvaluator class
This is the interface to a lightweight object capable of evaluating texture color throughout uvw space. Derive from this class to create your own texture evaluator to return from a custom RenderTexture.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

TextureEvaluator()
Base class constructor
TextureEvaluator(TextureEvaluatorFlags evaluatorFlags)
Base class constructor

## Methods (9)

Dispose()
For Dispose pattern
Dispose(Boolean disposing)
For Dispose pattern
GetColor(Point3d uvw, Vector3d duvwdx, Vector3d duvwdy,Color4f color)
Optimized version of GetColor for callers. Much faster in the case of a native (C++) evaluator.
GetColor(Point3d uvw, Vector3d duvwdx, Vector3d duvwdy)
Get the color of the texture at a particular point in uvw space. May be called from within a rendering shade pipeline. note For ray differentials see Pharr Humphreys, "Physically Based Rendering", chapter 11.
Initialize()
Call this function before calling GetColor for the first time. Ideally, this should be on the main thread, but you can also call it on a worker thread as long as you are sure that Initialize() or GetColor() cannot be called at the same time on another thread.
WriteToByteArray(Int32 width,Int32 height)
Fast access to bitmap evaluator - supply size (which you will probably have received from CRhRdkTexture::PixelSize) to see if the data can be extracted direct to a width*height*4 array of unsigned chars.
WriteToByteArray2(Int32 width,Int32 height)
Fast access to bitmap evaluator - supply size (which you will probably have received from CRhRdkTexture::PixelSize) to see if the data can be extracted direct to a width*height*4 array of unsigned chars.
WriteToFloatArray(Int32 width,Int32 height)
Fast access to bitmap evaluator - supply size (which you will probably have received from CRhRdkTexture::PixelSize) to see if the data can be extracted direct to a width*height*4 array of unsigned chars.
WriteToFloatArray2(Int32 width,Int32 height)
Fast access to bitmap evaluator - supply size (which you will probably have received from CRhRdkTexture::PixelSize) to see if the data can be extracted direct to a width*height*4 array of unsigned chars.
