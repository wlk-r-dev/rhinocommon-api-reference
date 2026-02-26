# DigitizerPlugIn

DigitizerPlugIn
DigitizerPlugIn class
A Rhino plug-in that interfaces with 3-D digitizing or input devices.
**Inheritence: Rhino.PlugIns.PlugIn→DigitizerPlugIn**


### Derived Classes:

Namespace: Rhino.PlugIns

## Constructors (2)

DigitizerPlugIn()
PlugIn()

## Properties (18)

AddToHelpMenu
Called by Rhino to determine if the plug-in name should be added to the Rhino Help/Plug-ins menu.
AskOnLoadProtection
If true, Rhino will display a warning dialog when load-protected plug-ins are attempting to load. If false, load-protected plug-ins will silently not load.
Assembly
Source assembly for this plug-in.
Description
Returns the description of the plug-in, as found in the plug-in's assembly attributes.
DigitizerUnitSystem
Unit system of the points the digitizer passes to SendPoint(). Rhino uses this value when it calibrates a digitizer. This unit system must be not change.
Id
Returns the Guid, or unique Id, of the plug-in.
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
PointTolerance
The point tolerance is the distance the digitizer must move (in digitizer coordinates) for a new point to be considered real rather than noise. Small desktop digitizer arms have values like 0.001 inches and 0.01 millimeters. This value should never be smaller than the accuracy of the digitizing device.
Settings
Persistent plug-in settings.
SettingsDirectory
Get the plug-in's settings directory. This is the directory where the plug-in's persistent settings files are saved. This directory will be located in the user's profile folder. Note, this does not verify the directory exists.
SettingsDirectoryAllUsers
Get the plug-in's "all users" settings directory. This directory will be located in the system's program data folder. Note, this does not verify the directory exists.
Version
Returns the version of the plug-in, as found in the plug-in's assembly attributes.
WindowPositionSettings

## Methods (55)

AskUserForLicense(LicenseBuildType productBuildType,Boolean standAlone,String textMask,Object parentWindow, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate onLeaseChangedDelegate)
CommandSettings(String name)
CreateCommands()
Called right after plug-in is created and is responsible for creating all of the commands in a given plug-in. The base class implementation Constructs an instance of every publicly exported command class in your plug-in's assembly.
DisplayHelp(IntPtr windowHandle)
Called by Rhino if AddToHelpMenu is True and menu item associated with this plug-in is selected.
DocumentPropertiesDialogPages(RhinoDoc doc, List<OptionsDialogPage> pages)
Override this function if you want to extend the document properties sections of the options dialog. This function is called whenever the user brings up the Options dialog.
EnableDigitizer(Boolean enable)
Called by Rhino to enable/disable input from the digitizer. If enable is True and EnableDigitizer() returns false, then Rhino will not calibrate the digitizer.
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
Icon(Size size)
Returns the plug-in's icon in bitmap form.
IdFromFileName(String filename)
Attempt to get a plugiin id from just the filename of a plug-in
IdFromName(String pluginName)
Gets the id of an installed plug-in giving the plug-in's name.
IdFromPath(String pluginPath)
Gets the id of an installed plug-in giving the plug-in's file path.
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
OnLoad(String errorMessage)
Is called when the plug-in is being loaded.
OnShutdown()
OptionsDialogPages(List<OptionsDialogPage> pages)
Override this function if you want to extend the options dialog. This function is called whenever the user brings up the Options dialog.
PathFromId(Guid pluginId)
Gets the path to an installed plug-in given the id of that plug-in
PathFromName(String pluginName)
Gets the path to an installed plug-in given the name of that plug-in
PlugInExists(Guid id,Boolean loaded,Boolean loadProtected)
Verifies that a Rhino plug-in is installed.
RaiseOnPlugInSettingsSavedEvent()
Raise any pending OnPlugInSettingsSaved events, the events are normally queued while a command is running and fired while Rhino is in an idle state. Calling this method will raise any pending changed events regardless of Rhino's current idle state or if a command is running.
ReadDocument(RhinoDoc doc,BinaryArchiveReader archive,FileReadOptions options)
Called whenever a Rhino document is being loaded and plug-in user data was encountered written by a plug-in with this plug-in's GUID.
RegisterCommand(Command command)
ResetMessageBoxes()
ReturnLicense()
Returns, or releases, a product license that was obtained from the Rhino licensing system. Note, most plug-ins do not need to call this as the Rhino licensing system will return all licenses when Rhino shuts down.
SavePluginSettings(Guid plugInId)
SaveSettings()
Write settings to disk which will raise a <b>SettingsSaved</b> event.
SendPoint(Point3d point, MouseButton mousebuttons,Boolean shiftKey,Boolean controlKey)
If the digitizer is enabled, call this function to send a point to Rhino. Call this function as much as you like. The digitizers that Rhino currently supports send a point every 15 milliseconds or so. This function should be called when users press or release any digitizer button.
SendRay(Ray3d ray, MouseButton mousebuttons,Boolean shiftKey,Boolean controlKey)
If the digitizer is enabled, call this function to send a point and direction to Rhino. Call this function as much as you like. The digitizers that Rhino currently supports send a point every 15 milliseconds or so. This function should be called when users press or release any digitizer button.
SetLicenseCapabilities(String textMask, LicenseCapabilities capabilities,Guid licenseId)
SetLoadProtection(Guid pluginId,Boolean loadSilently)
Set load protection state for a certain plug-in
ShouldCallWriteDocument(FileWriteOptions options)
Called whenever a Rhino is about to save a .3dm file. If you want to save plug-in document data when a model is saved in a version 5 .3dm file, then you must override this function to return True and you must override WriteDocument().
WriteDocument(RhinoDoc doc,BinaryArchiveWriter archive,FileWriteOptions options)
Called when Rhino is saving a .3dm file to allow the plug-in to save document user data.
