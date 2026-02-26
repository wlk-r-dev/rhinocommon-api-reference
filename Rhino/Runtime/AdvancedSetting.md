# AdvancedSetting

AdvancedSetting
AdvancedSetting enum
Advanced setting Id

### Derived Classes:

Namespace: Rhino.Runtime
Values (30)
UseNewDraftAngleAnalysisUi = 0
UseNewDraftAngleAnalysisUi bool Value, defaults to true
UseCompressionWhenSaving = 1
Use compressed buffers when saving 3dm files (default is true).
TestAdvancedString = 2
String value, defaults to "test string"
TestAdvancedInt = 3
Integer value, defaults 123
PdfOptionalContentGroups = 4
How optional content should be included when exporting PDF files
LeaveFloatingPanelsHiddenOnMac = 5
Bool value used on Mac to satisfy a user request to hide floating stuff when a command starts and leave it hidden when the command ends. This is False by default. https://mcneel.myjetbrains.com/youtrack/issue/RH-57945
DisableFileWatchers = 6
Disable file watchers, using to diagnose Mac Rhino mystery crashes https://mcneel.myjetbrains.com/youtrack/issue/RH-52805
EnableCheckForUpdates = 7
Auto check for update, enabled by default on Mac, does not show up in Windows https://mcneel.myjetbrains.com/youtrack/issue/RH-60427
LeftJustifyNumericText = 8
Mainly an issue on Windows; there are different numeric controls scattered across the product and no consistent text alignment. This is an attempt to provide a way to control the preferred alignment style.
EnableWindowsGestures = 9
https://mcneel.myjetbrains.com/youtrack/issue/RH-62173 Disable gestures for Windows views for a customer who was complaining when upgrading.
MakeInteriorNgonVertexesSelectable = 10
Set this to False if you only want boundary vertexes selectable when you run PointsOn. https://mcneel.myjetbrains.com/youtrack/issue/RH-62140
MacDisplayOldVersionAutosaveWarning = 11
Set this to True if you want to be warned about autosave for old file versions on Mac. https://mcneel.myjetbrains.com/youtrack/issue/RH-62359
UseNewMissingFontUI = 12
Set this to True if you want to be use the new missing font mapping UI. https://mcneel.myjetbrains.com/youtrack/issue/RH-62642
ExportDocumentUserText = 13
Set to True to write document user text on Export and Copy/Paste. Set to False to not write document user text (default). https://mcneel.myjetbrains.com/youtrack/issue/RH-63589
CommandsToIgnoreWhenAutoHidingToolPalettes = 14
String list of command names to ignore when closing tool-palette on begin command. https://mcneel.myjetbrains.com/youtrack/issue/RH-65131
DisplayNonOriginModelBasepointWarning = 15
Set this to True if you want to be warned about ModelBasepoints that are not set to the origin on open/import. https://mcneel.myjetbrains.com/youtrack/issue/RH-67520
UseEntireWidthForTopBand = 16
Use the entire client width for top and bottom dock sites https://mcneel.myjetbrains.com/youtrack/issue/RH-67783
UseMFCMenuBar = 17
Experimenting with using a CMFCMenuBar to host main frame menu with a CMFCVisualManager derived class for styling the menu. https://mcneel.myjetbrains.com/youtrack/issue/RH-70314
IgnoreRUIPlatform = 18
Will ignore the platforms attribute in RUI files when set. Requires restarting Rhino to take affect. https://mcneel.myjetbrains.com/youtrack/issue/RH-70777
EnableMcNeelOnlyFeatures = 19
Enable McNeel only features for a particular user
UseRhinoColorsForModalDialogs = 20
Enable to use Eto Appearance page only
AcadExportSelectUnexportableObjects = 21
Set to True to select objects that could not be exported to DWG, either becuase the object was invalid or the exporter failed for whatever reason. https://mcneel.myjetbrains.com/youtrack/issue/RH-77693
AcadExportSortLayers = 22
Temporary advanced settings for 8.x so no UI is required. Will be removed in 9.x when proper UI us added. https://mcneel.myjetbrains.com/youtrack/issue/RH-78977 https://mcneel.myjetbrains.com/youtrack/issue/RH-28804 https://mcneel.myjetbrains.com/youtrack/issue/RH-48103
AcadExportWriteEmptyLayers = 23
ditto
DisableModelAndPageUnitsDifferDialog = 24
Advanced settings to re-enable the units helper dialogs. see https://mcneel.myjetbrains.com/youtrack/issue/RH-81439
DisablePageUnitsNotInchesOrMMDialog = 25
ditto
UseLegacyCurveJoiner = 26
6-May-2024 Dale Fugier, https://mcneel.myjetbrains.com/youtrack/issue/RH-81815
UseLegacyBrepCapper = 27
13-Jun-2024 Dale Fugier, https://mcneel.myjetbrains.com/youtrack/issue/RH-82566
HideFloatingWindowsOnDeactivate = 28
19-Sep-2024 Dale Fugier, https://mcneel.myjetbrains.com/youtrack/issue/RH-83845
RecordAnimationTargetFolder = 29
14-Oct-2024 Nathan Letwory, https://mcneel.myjetbrains.com/youtrack/issue/RH-79386
