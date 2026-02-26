# Utilities

Utilities
Utilities class

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

Utilities()
Initializes a new instance of the Utilities class

## Properties (4)

DefaultRenderPlugInId
Get the plug-in Id for the default render plug-in
ShowIncompatibleEnvironments
Specifies whether incompatible content should be shown in the corresponding editor.
ShowIncompatibleMaterials
Specifies whether incompatible content should be shown in the corresponding editor.
ShowIncompatibleTextures
Specifies whether incompatible content should be shown in the corresponding editor.

## Methods (14)

ChangeContentType(RenderContent oldContent,Guid newType,Boolean harvestParameters)
Changes the type of a content. This deletes the content and creates a replacement of the specified type allowing the caller to decide about harvesting.
FindFile(RhinoDoc doc,String fullPathToFile,Boolean unpackFromBitmapTableIfNecessary)
Finds a file and also handles network shares. This is a replacement for CRhinoFileUtilities::FindFile().
FindFile(RhinoDoc doc,String fullPathToFile)
Finds a file and also handles network shares. This is a replacement for CRhinoFileUtilities::FindFile().
GetUnpackedFilesCacheFolder(RhinoDoc doc,Boolean create)
Gets a folder associated with the document for unpacking textures to
IsCachedTextureFileInUse(String textureFileName)
Determines if any texture in any persistent content list is using the specified file name for caching.
LoadPersistentRenderContentFromFile(UInt32 docSerialNumber,String filename)
Loads a content from a library file and adds it to the persistent content list of a particular document.
MoveWindow(IntPtr hwnd,Rectangle rect,Boolean bRepaint,Boolean bRepaintNC)
PromptForSaveImageFileParameters(String filename,Int32 width,Int32 height,Int32 colorDepth)
Prompts the user for a save file name and the width, height and depth of an image to be saved.
SafeFrameEnabled(RhinoDoc doc)
Queries whether or not the Safe Frame is visible.
SetDefaultRenderPlugIn(Guid pluginId)
Set default render application
ShowContentChooser(RhinoDoc doc,Guid defaultType,Guid defaultInstanceId, RenderContentKind kinds, ContentChooserFlags flags,String presetCategory, IEnumerable<string> categories, IEnumerable<Guid> types,Guid[] instanceIdsOut)
Shows the content chooser to allow the user to select a new or existing content, or multiple contents.
ShowContentChooser(RhinoDoc doc,Guid defaultType,Guid defaultInstanceId, RenderContentKind kinds, ShowContentChooserFlags flags,String presetCategory, IEnumerable<string> categories, IEnumerable<Guid> types,Guid[] instanceIdsOut)
Shows the content chooser to allow the user to select a new or existing content, or multiple contents.
ShowContentChooser(Guid defaultType,Guid defaultInstanceId, RenderContentKind kinds,Guid instanceIdOut, ShowContentChooserFlags flags, RhinoDoc doc)
Shows the content chooser to allow the user to select a new or existing content.
ShowIORMenu(IntPtr hwnd,Point pt,Double outIOR,String outString)
Display and track the context menu.
