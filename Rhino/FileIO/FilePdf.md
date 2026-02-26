# FilePdf

FilePdf
FilePdf class
Support for PDF file format

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FilePdf()
Initializes a new instance of the FilePdf class

## Properties (1)

LayersAsOptionalContentGroups
Add layers as "optional content groups" to the PDF. This is the visible layer tree available in PDF viewers

## Methods (12)

AddPage(ViewCaptureSettings settings)
Add a new page to this document and draw a viewport into it based on provided ViewCaptureSettings
AddPage(Int32 widthInDots,Int32 heightInDots,Int32 dotsPerInch)
Add a blank page to this document
Create()
Create a new instance of a FilePdf class
DrawBitmap(Int32 pageNumber,Bitmap bitmap,Single left,Single top,Single width,Single height,Single rotationInDegrees)
Draw a bitmap
DrawLine(Int32 pageNumber,PointF from,PointF to,Color strokeColor,Single strokeWidth)
Draw a line
DrawPolyline(Int32 pageNumber,PointF[] polyline,Color fillColor,Color strokeColor,Single strokeWidth)
Draw a polyline path
DrawText(Int32 pageNumber,String text,Double x,Double y,Single heightPoints,Font onfont,Color fillColor,Color strokeColor,Single strokeWidth,Single angleDegrees,TextHorizontalAlignment horizontalAlignment,TextVerticalAlignment verticalAlignment)
Draw text on a page
FirePreWriteEvent()
Called by the framework to fire a PreWrite event
PdfDocumentImplementation()
Get actual implementation of PdfDocument class
Read(String path, RhinoDoc doc, FilePdfReadOptions options)
Read a PDF file into a RhinoDoc
Write(Stream stream)
Write PDF to a stream
Write(String filename)
Write PDF to a file
