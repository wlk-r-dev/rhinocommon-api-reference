# RenderContentSerializer

RenderContentSerializer
RenderContentSerializer class
Used to import and export custom render content such as materials, environments and textures. You must override RenderPlugIn.RenderContentSerializers() and return an array of derived RenderContentSerializer class types to add to the content browsers.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

RenderContentSerializer(string fileExtension, RenderContentKind contentKind, bool canRead, bool canWrite)
Protected constructor to be called from derived class

## Properties (7)

CanRead
If True then the file type can be imported and will be included in the file open box when importing the specified render content kind.
CanWrite
If True then the file type can be exported and will be included in the file save box when exporting the specified render content kind.
ContentKind
Kind of content created when importing or exporting this file type - ie, Material, Texture or Environment
ContentType
Kind of content created when importing or exporting this file type. Obsolete - use ContentKind
EnglishDescription
English string describing this plug-in
FileExtension
File extension associated with this serialize object
LocalDescription
Localized plug-in description

## Methods (7)

CanLoadMultiple()
If True the plug-in is capable of loading multiple contents.
LoadMultiple(RhinoDoc doc, IEnumerable<string> fileNames, RenderContentKind contentKind, LoadMultipleFlags flags)
Create any number of new render contents loaded from any number of files.
Read(String pathToFile)
Called to when importing a file, file should be parsed and converted to a valid RenderContent object.
RegisterSerializer(Guid id)
Register the RenderContentSerializer
ReportContentAndFile(RenderContent renderContent,String pathToFile,Int32 flags)
This is called from your implementation of LoadMultiple() to add a content and the file it was loaded from when the LoadMultipleFlags.Preload flag is NOT set. See LoadMultiple() for an explanation of this method's use.
ReportDeferredContentAndFile(RenderContent renderContent,String pathToFile,Int32 flags)
This is called from your implementation of LoadMultiple() to add a 'deferred' content and the file it will be loaded from when the LoadMultipleFlags.Preload flag is set. See LoadMultiple() for an explanation of this method's use. \param c is the deferred content. \param wszFullPath is the full path to the file that 'c' will be loaded from. \param flags is reserved for future use; you should pass zero. \param pReserved is reserved for future use; you should pass nullptr. */
Write(String pathToFile, RenderContent renderContent, CreatePreviewEventArgs previewArgs)
Called to save a custom RenderContent object as an external file.
