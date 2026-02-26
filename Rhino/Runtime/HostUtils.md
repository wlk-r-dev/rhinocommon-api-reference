# HostUtils

HostUtils
HostUtils class
Contains static methods to deal with the runtime environment.

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

HostUtils()
Initializes a new instance of the HostUtils class

## Properties (23)

ComputerSerialNumber
Gets the serial number of the computer running Rhino.
CurrentOSLanguage
Get the current operating system language.
DeviceId
The DeviceId is a unique, stable ID that anonymously identifies the device that Rhino is running on. It is computed based on hardware information that should not change when the OS is upgraded, or if commonly modified hardware are added or removed from the computer. The machine-specific information is hashed using a cryptographic hash to make it anonymous.
DeviceName
Name of the computer running Rhino. If the computer is part of a Windows Domain, the computer name has "@[DOMAIN]" appended.
IsPreRelease
Returns True when Rhino build is Beta or WIP, False otherwise
OperatingSystemBuildNumber
Returns Operating System Build Number "11763" | "7601" | ... | "Unknown"
OperatingSystemEdition
Returns Operating System Edition: "Professional" | "ServerDatacenter" | ... | "Unknown"
OperatingSystemInstallationType
Returns Operating System Installation Type: "Client" | "Server" | "Unknown"
OperatingSystemProductName
Returns Operating System Edition: "Professional" | "ServerDatacenter" | ... | "Unknown"
OperatingSystemVersion
Returns Operating System Version "6.1" | "6.3" | ... | "Unknown"
RhinoAssemblyDirectory
Gets the Rhino system managed assembly directory.
RunningAsRhinoInside
Indicates whether Rhino is running inside another application. returns False if Rhino.exe is the top-level application. returns True if some other application is the top-level application.
RunningInDarkMode
Returns True if the host operating system is in dark mode and Rhino supports dark mode.
RunningInMono
Tests if this process is currently executing under the Mono runtime.
RunningInNetCore
Tests if this process is currently executing under the .NET Core runtime.
RunningInNetFramework
Tests if this process is currently executing under the .NET Framework runtime.
RunningInRhino
Tests if RhinoCommon is currently executing inside of the Rhino.exe process. There are other cases where RhinoCommon could be running; specifically inside of Visual Studio when something like a windows form is being worked on in the resource editor or running stand-alone when compiled to be used as a version of OpenNURBS.
RunningInWindowsContainer
Tests if this process is currently executing inside a Windows Container.
RunningOniOS
Tests if this process is currently executing on the iOS platform.
RunningOnOSX
Tests if this process is currently executing on the Mac OSX platform.
RunningOnServer
Tests if this process is currently executing in a server environment.
RunningOnWindows
Tests if this process is currently executing on the Windows platform.
SendDebugToCommandLine
Gets or sets whether debug messages are printed to the command line.

## Methods (53)

AutoInstallPlugInFolder(Boolean currentUser)
Gets the auto install plug-in folder for machine or current user.
CallFromCoreRhino(String task)
Don't change this function in ANY way unless you chat with Steve first! This function is called by Rhino on initial startup and the signature must be exact
CheckForRdk(Boolean throwOnFalse,Boolean usePreviousResult)
Determines if the RDK is loaded.
ClearFpuExceptionStatus()
Clear FPU exception and busy flags (Intel assembly fnclex)
CreateCommands(PlugIn plugin)
Parses a plugin and create all the commands defined therein.
CreateCommands(IntPtr pPlugIn,Assembly pluginAssembly)
Parses a plugin and create all the commands defined therein.
CreatePlugIn(Type pluginType,Boolean printDebugMessages)
Instantiates a plug-in type and registers the associated commands and classes.
DebugDumpToString(BezierCurve bezierCurve)
Gets the debug dumps. This is a text description of the geometric contents. DebugDump() is intended for debugging and is not suitable for creating high quality text descriptions of an object.
DebugDumpToString(GeometryBase geometry)
Gets the debug dumps. This is a text description of the geometric contents. DebugDump() is intended for debugging and is not suitable for creating high quality text descriptions of an object.
DebugString(String format,Object[] args)
Prints a debug message to the Rhino Command Line. The message will only appear if the SendDebugToCommandLine property is set to true.
DebugString(String msg)
Prints a debug message to the Rhino Command Line. The message will only appear if the SendDebugToCommandLine property is set to true.
DescribeGeometry(GeometryBase geometry)
Returns a description that is similar to the one in the _What command, except for not mentioning units and other attribute data. This description is translated in the current Rhino version.
DisplayOleAlerts(Boolean display)
Defines if Ole alerts ("Server busy") alerts should be visualized.
This function makes no sense on Mono.
ExceptionReport(Exception ex)
Informs RhinoCommon of an exception that has been handled but that the developer wants to screen.
ExceptionReport(String source,Exception ex)
Informs RhinoCommon of an exception that has been handled but that the developer wants to screen.
ExecuteNamedCallback(String name, NamedParametersEventArgs args)
Execute a named callback
FileNameEndsWithRhinoBackupExtension(String fileName)
Strip file extension from file name and check to see if it is a valid Rhino backup file extension.
FileNameEndsWithRhinoExtension(String fileName)
Strip file extension from file name and check to see if it is a valid Rhino file extension.
GetAbsolutePath(String relativePath,Boolean bRelativePathisFileName,String relativeTo,Boolean bRelativeToIsFileName,String pathOut)
Call this method to convert a relative path to an absolute path relative to the specified path.
GetActivePlugInVersionFolders()
Recurses through the auto install plug-in folders and returns the directories containing "active" versions of plug-ins.
GetActivePlugInVersionFolders(Boolean currentUser)
Recurses through the auto install plug-in folders and returns the directories containing "active" versions of plug-ins.
GetAssemblySearchPaths()
Returns list of directory names where additional assemblies (plug-ins, DLLs, Grasshopper components) may be located
GetCurrentProcessInfo(String processName,Version processVersion)
Returns information about the current process. If Rhino is the top level process, processName is "Rhino". Otherwise, processName is the name, without extension, of the main module that is executing. For example, "compute.backend" or "Revit". processVersion is the System.Version of the running process. It is the FileVersion of the executable.
GetCustomComputeEndpoints()
Used by compute to define custom endpoints
GetPlatformService(String assemblyPath,String typeFullName)
For internal use only. Loads an assembly for dependency injection via IPlatformServiceLocator.
GetPrinterDPI(String printerName,Boolean horizontal)
Get the output resolution for a given printer.
GetPrinterFormMargins(String printerName,String formName,Boolean portrait,Double leftMillimeters,Double topMillimeters,Double rightMillimeters,Double bottomMillimeters)
Get limit margins for a given form (page size) and a given printer. This is the physical limit area that a printer can print on a given page
GetPrinterFormNames(String printerName)
Get list of form names available for a given printer
GetPrinterFormSize(String printerName,String formName,Double widthMillimeters,Double heightMillimeters)
Get the size of a sheet for a given form name / printer combination
GetPrinterNames()
Get list of printers available on this system
GetRhinoDotNetAssembly()
Only works on Windows. Returns None on Mac.
GetSystemProcessorCount()
Get the processor count on this hardware. It supports querying on CPUs with more than 64 processors (Windows).
GetSystemReferenceAssemblies()
Gets the system reference assemblies to use when compiling code dynamically with Roslyn. Includes RhinoCommon, Rhino.UI, and Eto.
InitializeRhinoCommon_RDK()
Makes sure all static RhinoCommon RDK components are set up correctly. This happens automatically when the RDK is loaded, so you probably won't have to call this method.
InitializeRhinoCommon()
Makes sure all static RhinoCommon components is set up correctly. This happens automatically when a plug-in is loaded, so you probably won't have to call this method.
InitializeZooClient()
Initializes the ZooClient and Rhino license manager, this should get called automatically when RhinoCommon is loaded so you probably won't have to call this method.
InPlaceConstCast(GeometryBase geometry,Boolean makeNonConst)
DO NOT USE UNLESS YOU ARE CERTAIN ABOUT THE IMPLICATIONS.
This is an expert user function which should not be needed in most cases. This function is similar to a const_cast in C++ to allow an object to be made temporarily modifiable without causing RhinoCommon to convert the class from const to non-const by creating a duplicate.
You must call this function with a True parameter, make your modifications, and then restore the const flag by calling this function again with a False parameter. If you have any questions, please contact McNeel developer support before using!
IsManagedDll(String path)
Inspects a dll to see if it is compiled as native code or as a .NET assembly
IsRhinoBackupFileExtension(String fileExtension)
Check to see if the file extension is a valid Rhino file extension.
IsRhinoFileExtension(String fileExtension)
Check to see if the file extension is a valid Rhino file extension.
LoadAssemblyFrom(String path)
Calls Assembly.LoadFrom in .NET 4.8. May call a different routine under .NET Core
LoadAssemblyFromStream(Stream stream)
Calls Assembly.Load(byte[]) in .NET 4.8. May call a different routine under .NET Core
LogDebugEvent(String message)
Logs a debug event. The function will log the filename and line number from where this function is called, in addition to the input message.
RecordInitInstanceTime(String description)
Used to help record times at startup with the -stopwatch flag to help determine bottlenecks in start up speed
RegisterComputeEndpoint(String endpointPath,Type t)
Register a class that can participate as a compute endpoint
RegisterDynamicCommand(PlugIn plugin,Command cmd)
Adds a new dynamic command to Rhino.
RegisterNamedCallback(String name, EventHandler<NamedParametersEventArgs> callback)
Register a named callback
RemoveNamedCallback(String name)
Remove a named callback from the dictionary of callbacks
RhinoCommonExceptionHandler(String title,Object sender,Exception ex)
For internal use only!!! Unhanded exception handler, writes stack trace to RhinoDotNet.txt file
SendLogMessageToCloudCallbackProc(LogMessageType msg_type,IntPtr pwStringClass,IntPtr pwStringDesc,IntPtr pwStringMessage)
Informs RhinoCommon of an message that has been handled but that the developer wants to screen.
SetInShutDown()
Informs the runtime that the application is shutting down.
ShutDownRhinoCommon_RDK()
Makes sure all static RhinoCommon RDK components are de-initialized so they aren't calling into space when the RDK is unloaded.
UnhandledThreadException(Object sender,ThreadExceptionEventArgs e)
Exception handler for exceptions occurring on the UI thread
