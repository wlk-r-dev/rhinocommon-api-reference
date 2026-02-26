# FileWriteOptions

FileWriteOptions
FileWriteOptions class

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (1)

FileWriteOptions()

## Properties (16)

DestinationFileName
For use on Apple frameworks only. Returns the final destination file name.
FileVersion
IncludeBitmapTable
The file written should include the bitmap table if your File Writing Plug-in supports it.
IncludeHistory
The file written should include history information if your File Writing Plug-In supports it.
IncludePreviewImage
The file written should include a preview image if your File Writing Plug-in supports it.
IncludeRenderMeshes
The file written should include the render meshes if your File Writing Plug-in supports it.
OptionsDictionary
Additional read options.
RhinoDoc
Source RhinoDoc that is being written
SuppressAllInput
SuppressDialogBoxes
If true, it means the command has been run with a '-', meaning you should not ask questions during writing. (no dialogs, no "getters", etc.)
UpdateDocumentPath
If a complete, current version, 3dm file is successfully saved, then the name of the file will be used to update the document's default file path and title and document will be marked as not modified.
WriteAsTemplate
Write as template
WriteGeometryOnly
If true, the file written should include only geometry File Writing Plug-in supports it.
WriteSelectedObjectsOnly
If true, this command should export only the objects currently selected in the Rhino model.
WriteUserData
If true, the file written should include User Data if your File Writing Plug-in supports it.
Xform

## Methods (2)

Dispose()
Dispose(Boolean disposing)
