# RenderPlugIn

RenderPlugIn
RenderPlugIn class
A Rhino rendering plugin; applies materials, textures, and lights to a scene to produce rendered images.
**Inheritence: Rhino.PlugIns.PlugIn→RenderPlugIn**


### Derived Classes:

Namespace: Rhino.PlugIns

## Constructors (2)

PlugIn()
RenderPlugIn()

## Properties (20)

AddToHelpMenu
Called by Rhino to determine if the plug-in name should be added to the Rhino Help/Plug-ins menu.
AskOnLoadProtection
If true, Rhino will display a warning dialog when load-protected plug-ins are attempting to load. If false, load-protected plug-ins will silently not load.
Assembly
Source assembly for this plug-in.
Description
Returns the description of the plug-in, as found in the plug-in's assembly attributes.
Id
Returns the Guid, or unique Id, of the plug-in.
InitialChannelToDisplay
InstalledPlugInCount
Returns the number of installed Rhino plug-ins.
LicenseId
LoadAtStartup
LoadTime
Plug-ins are typically loaded on demand when they are first needed. You can change this behavior to load the plug-in at during different stages in time by overriding this property.
LocalPlugInName
Optionally override this to provide a localized plug-in name
Name
Returns the name of the plug-in, as found in the plug-in's assembly attributes.
PerferBasicContent
Set to True if you would like Rhino to quickly create a basic render content in response to 'Create New' commands. Set to False if you would prefer Rhino to display the render content chooser dialog.
Settings
Persistent plug-in settings.
SettingsDirectory
Get the plug-in's settings directory. This is the directory where the plug-in's persistent settings files are saved. This directory will be located in the user's profile folder. Note, this does not verify the directory exists.
SettingsDirectoryAllUsers
Get the plug-in's "all users" settings directory. This directory will be located in the system's program data folder. Note, this does not verify the directory exists.
SupportedChannels
Override to communicate that the renderer supports more channels beside the default channels RGBA, Depth, Normal, Albedo. See RenderWindow.StandardChannels. RenderWindow.ChannelId can be used to get the GUIDs for the channels to support
SupportsEditProperties
Override this property and return True if your plug-in supports decals and overrides <b>ShowDecalProperties</b>
Version
Returns the version of the plug-in, as found in the plug-in's assembly attributes.
WindowPositionSettings

## Methods (82)

AllowChooseContent(RenderContent content)
Default implementation returns True which means the content can be picked from the content browser by the user. Override this method and return False if you don't want to allow a certain content contentType to be picked from the content browser while your render engine is current.
AskUserForLicense(LicenseBuildType productBuildType,Boolean standAlone,String textMask,Object parentWindow, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate onLeaseChangedDelegate)
CommandSettings(String name)
CreateCommands()
Called right after plug-in is created and is responsible for creating all of the commands in a given plug-in. The base class implementation Constructs an instance of every publicly exported command class in your plug-in's assembly.
CreatePreview(CreatePreviewEventArgs args)
Creates the preview bitmap that will appear in the content editor's thumbnail display when previewing materials and environments. If this function is not overridden or the PreviewImage is not set on the arguments, then the internal OpenGL renderer will generate a simulation of the content. This function is called with four different preview quality settings. The first quality level of RealtimeQuick is called on the main thread and needs to be drawn as fast as possible. This function is called with the other three quality settings on a separate thread and are meant for generating progressively refined preview.
CreateTexture2dPreview(CreateTexture2dPreviewEventArgs args)
Creates the preview bitmap that will appear in the content editor's thumbnail display when previewing textures in 2d (UV) mode. If this function is not overridden or the PreviewImage is not set on the arguments, then the internal OpenGL renderer will generate a simulation.
CurrentRendererSupportsFeature(RenderFeature feature)
CustomChannelName(Guid id)
Return the localized name of your custom channel.
DisplayHelp(IntPtr windowHandle)
Called by Rhino if AddToHelpMenu is True and menu item associated with this plug-in is selected.
DocumentPropertiesDialogPages(RhinoDoc doc, List<OptionsDialogPage> pages)
Override this function if you want to extend the document properties sections of the options dialog. This function is called whenever the user brings up the Options dialog.
EnableAssignMaterialButton()
Called to enable/disable the "Material" button located on the "Material" tab in the Properties and Layer dialog boxes. The default return value is False which will disable the button. If the button is disabled then the OnAssignMaterial function is never called.
EnableCreateMaterialButton()
Called to enable/disable the "New" button located on the "Material" in the Properties and Layer dialog boxes. The default return value is False which will disable the button. If the button is disabled then the OnEditMaterial function is never called.
EnableEditMaterialButton(RhinoDoc doc,Material material)
Called to enable/disable the "Edit" button located on the "Material" in the Properties and Layer dialog boxes. The default return value is False which will disable the button. If the button is disabled then the OnEditMaterial function is never called.
Find(Guid plugInId)
Finds the plug-in instance that was loaded from a given plug-in Id.
Find(Assembly pluginAssembly)
Finds the plug-in instance that was loaded from a given assembly.
FlushSettingsSavedQueue()
GetCommands()
All of the commands associated with this plug-in.
GetEnglishCommandNames(Guid pluginId)
Gets names of all "non-test" commands for a given plug-in.
GetInstalledPlugInFolders()
GetInstalledPlugInNames()
Returns the names of all installed Rhino plug-ins.
GetInstalledPlugInNames(PlugInType typeFilter,Boolean loaded,Boolean unloaded,Boolean localizedPlugInName)
Gets a list of installed plug-in names. The list can be restricted by some filters.
GetInstalledPlugInNames(PlugInType typeFilter,Boolean loaded,Boolean unloaded)
Gets a list of installed plug-in names. The list can be restricted by some filters.
GetInstalledPlugIns()
Get a list of all registered plug-in's regardless of if they are loaded or not.
GetInstalledPlugIns(Boolean localizedPlugInName)
Get a list of all registered plug-in's regardless of if they are loaded or not.
GetLicense(LicenseBuildType productBuildType, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate leaseChangedDelegate)
Verifies that there is a valid product license for your plug-in, using the Rhino licensing system. If the plug-in is installed as a standalone node, the locally installed license will be validated. If the plug-in is installed as a network node, a loaner license will be requested by the system's assigned Zoo server. If the Zoo server finds and returns a license, then this license will be validated. If no license is found, then the user will be prompted to provide a license key, which will be validated.
GetLicense(LicenseCapabilities licenseCapabilities,String textMask, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate leaseChangedDelegate)
Verifies that there is a valid product license for your plug-in, using the Rhino licensing system. If the plug-in is installed as a standalone node, the locally installed license will be validated. If the plug-in is installed as a network node, a loaner license will be requested by the system's assigned Zoo server. If the Zoo server finds and returns a license, then this license will be validated. If no license is found, then the user will be prompted to provide a license key, which will be validated.
GetLicenseOwner(String registeredOwner,String registeredOrganization)
Get the customer name and organization used when entering the product license.
GetLoadProtection(Guid pluginId,Boolean loadSilently)
Get load protection state for a plug-in
GetPlugInInfo(Guid pluginId)
Returns detailed information about an installed Rhino plug-in.
GetPlugInObject()
GetPluginSettings(Guid plugInId,Boolean load)
GetRenderSettingsSections()
This function returns a list of Guids for the render settings pages that should be displayed.
Icon(Size size)
Returns the plug-in's icon in bitmap form.
IdFromFileName(String filename)
Attempt to get a plugiin id from just the filename of a plug-in
IdFromName(String pluginName)
Gets the id of an installed plug-in giving the plug-in's name.
IdFromPath(String pluginPath)
Gets the id of an installed plug-in giving the plug-in's file path.
InitializeDecalProperties(ref List<NamedValue> properties)
Initialize your custom decal properties here. The input list will be empty - add your default named property values and return.
IsTextureSupported(RenderTexture texture)
Returns True if this renderer can render the texture natively without needing it to be baked into a bitmap, False otherwise. By default, returns False for all textures.
LoadComputeExtensionPlugins()
Used by compute's startup code to load plug-ins that have registered custom endpoints
LoadPlugIn(Guid pluginId,Boolean loadQuietly,Boolean forceLoad)
Loads an installed plug-in.
LoadPlugIn(Guid pluginId)
Loads an installed plug-in.
LoadPlugIn(String path,Guid plugInId)
Attempt to load a plug-in at a path. Loaded plug-ins are remembered by Rhino between sessions, so this function can also be considered a plug-in installation routine
NameFromPath(String pluginPath)
Gets a plug-in name for an installed plug-in given the path to that plug-in.
ObjectPropertiesPages(List<ObjectPropertiesPage> pages)
Override this function is you want to extend the object properties dialog
ObjectPropertiesPages(ObjectPropertiesPageCollection collection)
Override this function is you want to extend the object properties dialog. This method will be called each time a new document is created for each instance of a object properties panel. On Windows there will be a single panel per document but on Mac there may be many properties panel per document.
OnAssignMaterial(IntPtr parent, RhinoDoc doc,Material material)
This function is called by the Object Properties and Layer Control dialogs when the "Material" button is pressed in the "Render" tab. This is only called if EnableAssignMaterialButton returns true.
OnCreateMaterial(IntPtr parent, RhinoDoc doc,Material material)
This function is called by the Object Properties and Layer Control dialogs when the "New" button is pressed in the "Material" tab. This is only called if EnableCreateMaterialButton returns true.
OnEditMaterial(IntPtr parent, RhinoDoc doc,Material material)
This function is called by the Object Properties and Layer Control dialogs when the "Edit" button is pressed in the "Material" tab. This is only called if EnableEditMaterialButton returns true. A return value of True means the material has been updated.
OnLoad(String errorMessage)
Is called when the plug-in is being loaded.
OnSetCurrent(Boolean current)
This plug-in (has become)/(is no longer) the current render plug-in
OnShutdown()
OptionsDialogPages(List<OptionsDialogPage> pages)
Override this function if you want to extend the options dialog. This function is called whenever the user brings up the Options dialog.
PathFromId(Guid pluginId)
Gets the path to an installed plug-in given the id of that plug-in
PathFromName(String pluginName)
Gets the path to an installed plug-in given the name of that plug-in
PlugInExists(Guid id,Boolean loaded,Boolean loadProtected)
Verifies that a Rhino plug-in is installed.
PreviewRenderType()
Tell what kind of preview rendering your renderer supports.
RaiseOnPlugInSettingsSavedEvent()
Raise any pending OnPlugInSettingsSaved events, the events are normally queued while a command is running and fired while Rhino is in an idle state. Calling this method will raise any pending changed events regardless of Rhino's current idle state or if a command is running.
ReadDocument(RhinoDoc doc,BinaryArchiveReader archive,FileReadOptions options)
Called whenever a Rhino document is being loaded and plug-in user data was encountered written by a plug-in with this plug-in's GUID.
RegisterCommand(Command command)
RegisterCustomRenderSaveFileTypes(CustomRenderSaveFileTypes saveFileTypes)
Override this method to add custom file types to the render window save file dialog.
RegisterRenderPanels(RenderPanels panels)
Override this method and call <b>RenderPanels.RegisterPanel(PlugIn, RenderPanelType, Type, string, bool, bool)</b> to add custom render UI to the render output window.
RegisterRenderTabs(RenderTabs tabs)
Override this method and call <b>RenderTabs.RegisterTab(PlugIn, Type, Guid, string, Icon)</b> to add custom tabs to the render output window
Render(RhinoDoc doc,RunMode mode,Boolean fastPreview)
Called by Render and RenderPreview commands if this plug-in is set as the default render engine.
RenderContentSerializers()
Called by Rhino when it is time to register RenderContentSerializer derived classes. Override this method and return an array of an instance of each serialize custom content object you wish to add.
RenderOptionsDialogPage(RhinoDoc doc)
Override this method to replace the render properties page in the Rhino document properties dialog. The default implementation returns null which means just use the default Rhino page.
RenderSettingsCustomSections(List<ICollapsibleSection> sections)
Override this function to provide custom sections for the render settings panel that are displayed when your plug-in is the current render plug-in.
RenderSettingsSections()
Override this method to provide the UUIDs of all sections that should be displayed in the Render Settings tab when this is the current renderer.The default implementation adds all the RDK's built-in Render Settings sections. These UUIDs start with the prefix uuidRenderSettingsSection'. They can be found in RhRdkUuids.h
RenderWindow(RhinoDoc doc,RunMode modes,Boolean fastPreview,RhinoView view, Rectangle rect,Boolean inWindow,Boolean blowup)
RenderWindow(RhinoDoc doc,RunMode modes,Boolean fastPreview,RhinoView view, Rectangle rect,Boolean inWindow)
This function is obsolete and only exists for legacy purposes. Do not override this function - prefer overriding the version with the blowup parameter.
ResetMessageBoxes()
ReturnLicense()
Returns, or releases, a product license that was obtained from the Rhino licensing system. Note, most plug-ins do not need to call this as the Rhino licensing system will return all licenses when Rhino shuts down.
SavePluginSettings(Guid plugInId)
SaveSettings()
Write settings to disk which will raise a <b>SettingsSaved</b> event.
SetLicenseCapabilities(String textMask, LicenseCapabilities capabilities,Guid licenseId)
SetLoadProtection(Guid pluginId,Boolean loadSilently)
Set load protection state for a certain plug-in
ShouldCallWriteDocument(FileWriteOptions options)
Called whenever a Rhino is about to save a .3dm file. If you want to save plug-in document data when a model is saved in a version 5 .3dm file, then you must override this function to return True and you must override WriteDocument().
ShowDecalProperties(ref List<NamedValue> properties)
Override this function to handle showing a modal dialog with your plug-in's custom decal properties. You will be passed the current properties for the object being edited. The defaults will be set in InitializeDecalProperties.
SunCustomSections(List<ICollapsibleSection> sections)
Override this function to provide custom sections for the sun panel that are displayed when your plug-in is the current render plug-in.
SupportedOutputTypes()
Returns a list of output types which your renderer can write.
The default implementation returns BMP, JPG, PNG, TIF, TGA, HDR, EXR and RIMAGE.
SupportsFeature(RenderFeature feature)
Determines if your renderer supports a specific feature.
UiContentTypes()
Override this method to provide the UUIDs of all content types that should be presented to the user in the types combo box or the[+] button types menu.The default implementation adds only RDK's built-in types. Rhino automatically adds types in the most efficient way to minimize the list length. If you override this method, you may call the base class first to add the built-in types, a separator will be inserted at the end of the standard list followed by your own types. You may omit the base class call and only chosen types yourself, followed by a separator and your own types. A 'More Types...' item is automatically added when needed by Rhino. Specify a separator by adding uuidUiContentType_Separator.
WriteDocument(RhinoDoc doc,BinaryArchiveWriter archive,FileWriteOptions options)
Called when Rhino is saving a .3dm file to allow the plug-in to save document user data.
