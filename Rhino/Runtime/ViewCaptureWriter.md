# ViewCaptureWriter

ViewCaptureWriter
ViewCaptureWriter class
Callback system used by SVG and PDF exporter to generate documents. Not intended for general SDK usage

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

ViewCaptureWriter(double dpi, Size pageSize)

## Properties (2)

Dpi
PageSize

## Methods (14)

Draw(IntPtr constPtrPrintInfo, RhinoDoc doc)
DrawBitmap(Bitmap bitmap,Double m11,Double m12,Double m21,Double m22,Double dx,Double dy)
DrawCircle(PointF center,Single diameter, Color fillColor, Pen stroke)
DrawGradientHatch(DisplayPipeline pipeline, Hatch hatch,HatchPattern pattern, Color[] gradientColors,Single[] gradientStops, Point3d gradientPoint1, Point3d gradientPoint2,Boolean linearGradient, Color boundaryColor,Double pointScale,Double effectiveHatchScale)
DrawPath(PathPoint[] points, Pen pen,Boolean linearGradient,ColorStop[] stops, Point2d[] gradientPoints,Double pointScale)
DrawRectangle(RectangleF rect, Color fillColor,Single strokeWidth, Color strokeColor,Single cornerRadius)
DrawScreenText(String text, Color textColor,Double x,Double y,Single angle,Int32 horizontalAlignment,Single heightPoints,Font font)
FillPolygon(PointF[] points, Color fillColor)
Flush()
PopClipPath()
PushClipPath(PathPoint[] points)
PushClipPath(RectangleF rect)
SetClipPath(PathPoint[] points)
SupportsArc()
