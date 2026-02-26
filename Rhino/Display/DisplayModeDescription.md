# DisplayModeDescription

DisplayModeDescription
DisplayModeDescription class
Description of a how Rhino will display in a viewport. These are the modes that are listed under "Advanced display" in the options dialog.

### Derived Classes:

Namespace: Rhino.Display

## Properties (23)

AllowObjectAssignment
AmbientOcclusionId
ArtisticId
DisplayAttributes
EnglishName
GhostedId
Id
InMenu
LocalName
MonochromeId
PenId
PipelineLocked
RaytracedId
RenderedId
RenderedShadowsId
ShadedId
ShadedPipelineRequired
SupportsShadeCommand
SupportsShading
TechId
WireframeId
WireframePipelineRequired
XRayId

## Methods (14)

AddDisplayMode(DisplayModeDescription displayMode)
AddDisplayMode(String name)
Adds a new display mode.
CopyDisplayMode(Guid id,String name)
Copies an existing display mode.
DeleteDiplayMode(Guid id)
Deletes an existing display mode.
DeleteDisplayMode(Guid id)
Deletes an existing display mode.
Dispose()
Dispose(Boolean disposing)
ExportToFile(DisplayModeDescription displayMode,String filename)
Exports a DisplayModeDescription to a Windows-style .ini file.
FindByName(String englishName)
GetDisplayMode(Guid id)
GetDisplayModes()
Gets all display mode descriptions that Rhino currently knows about.
ImportFromFile(String filename,Boolean interactive)
Imports a DisplayModeDescription from a Windows-style .ini file.
ImportFromFile(String filename)
Imports a DisplayModeDescription from a Windows-style .ini file.
UpdateDisplayMode(DisplayModeDescription displayMode)
