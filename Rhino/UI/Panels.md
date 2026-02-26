# Panels

Panels
Panels class
Access to Rhino panels and register custom panels

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

Panels()
Initializes a new instance of the Panels class

## Properties (4)

EtoPanelStyleName
Style applied to Eto controls hosted by the Rhino.UI.Panels and Rhino.UI.ObjectProperties systems.
IconSize
Gets the panel icon size in logical units.
IconSizeInPixels
Gets the panel icon size in pixels.
ScaledIconSize
Gets the panel icon size in pixels with DPI scaling applied.

## Methods (44)

ChangePanelIcon(Type panelType,Icon icon)
Update the icon used for a panel tab.
ChangePanelIcon(Type panelType,String fullPathToResource)
Update the icon used for a panel tab.
ClosePanel(Guid panelId, RhinoDoc doc)
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.
ClosePanel(Guid panelId)
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.
ClosePanel(Type panelType, RhinoDoc doc)
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.
ClosePanel(Type panelType)
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.
DockBarIdInUse(Guid dockBarId)
For internal use, call this method to see if a dock bar Id is currently being used by any Rhino dock bar. Rhino
FloatPanel(Guid panelTypeId, FloatPanelMode mode)
Mac support: Display the specified panel in a floating window on Mac, the floating window will only contain the specified panel. Windows support: On Windows this will show or hide the floating container containing the specified panel. If the tab is docked with other tabs it will be floated in a new container.
FloatPanel(Type panelType, FloatPanelMode mode)
Mac support: Display the specified panel in a floating window on Mac, the floating window will only contain the specified panel. Windows support: On Windows this will show or hide the floating container containing the specified panel. If the tab is docked with other tabs it will be floated in a new container.
GetOpenPanelIds()
Get a list of the currently open panel tabs in Windows Rhino, on Mac Rhino it will be a list of the currently visible modeless panel dialogs.
GetPanel()
Return an instance of a .Net panel
GetPanel(RhinoDoc rhinoDoc)
Return an instance of a .Net panel
GetPanel(Guid panelId, RhinoDoc rhinoDoc)
Will return an instance of a .Net panel if the panel has been displayed at least once. Panel instances are not created until a panel is displayed.
GetPanel(Guid panelId,UInt32 documentSerialNumber)
Will return an instance of a .Net panel if the panel has been displayed at least once. Panel instances are not created until a panel is displayed.
GetPanel(Guid panelId)
Will return an instance of a .Net panel if the panel has been displayed at least once. Panel instances are not created until a panel is displayed.
GetPanel(UInt32 documentSerialNumber)
Return an instance of a .Net panel
GetPanels(RhinoDoc doc)
GetPanels(Guid panelId, RhinoDoc doc)
Gets the panels.
GetPanels(Guid panelId,UInt32 documentRuntimeSerialNumber)
Gets the panels.
GetPanels(UInt32 documentRuntimeSerialNumber)
Gets the panels.
IsHiding(ShowPanelReason reason)
Check to see if reason is equal to any of the show events
IsPanelVisible(Guid panelId,Boolean isSelectedTab)
Check to see if a panel is currently visible, if isSelectedTab is True then the tab must be the active tab as well.
IsPanelVisible(Guid panelId)
Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.
IsPanelVisible(Type panelType,Boolean isSelectedTab)
Check to see if a panel is currently visible, if isSelectedTab is True then the tab must be the active tab as well.
IsPanelVisible(Type panelType)
Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.
IsShowing(ShowPanelReason reason)
Check to see if reason is equal to any of the hide events
OnClosePanel(Guid panelId,UInt32 documentSerialNumber)
Call this method to raise the Closed event
OnShowPanel(Guid panelId,UInt32 documentSerialNumber,Boolean show)
Call this method to raise the Show event
OpenPanel(Guid dockBarId,Guid panelId,Boolean makeSelectedPanel)
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.
OpenPanel(Guid dockBarId,Guid panelId)
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.
OpenPanel(Guid dockBarId,Type panelType,Boolean makeSelectedPanel)
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.
OpenPanel(Guid dockBarId,Type panelType)
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.
OpenPanel(Guid panelId,Boolean makeSelectedPanel)
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.
OpenPanel(Guid panelId)
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.
OpenPanel(Type panelType,Boolean makeSelectedPanel)
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.
OpenPanel(Type panelType)
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.
OpenPanelAsSibling(Guid panelId,Guid siblingPanelId,Boolean makeSelectedPanel)
In Mac Rhino this will currently just call OpenPanel, in Windows Rhino this will look for a dock bar which contains the sibling panel and add this panel to that dock bar as necessary, if the panel was in another dock bar it will be moved to this dock bar.
OpenPanelAsSibling(Guid panelId,Guid siblingPanelId)
In Mac Rhino this will currently just call OpenPanel, in Windows Rhino this will look for a dock bar which contains the sibling panel and add this panel to that dock bar as necessary, if the panel was in another dock bar it will be moved to this dock bar.
PanelDockBar(Guid panelId)
Will always return Guid.Empty in Mac Rhino. In Windows Rhino it will look for the dock bar which contains the specified panel class Id and return the dock bar Id.
PanelDockBar(Type panelType)
Will always return Guid.Empty in Mac Rhino. In Windows Rhino it will look for the dock bar which contains the specified panel class Id and return the dock bar Id.
PanelDockBars(Guid panelId)
Will always return a empty array in Mac Rhino. In Windows Rhino it will look for any panel dock bars that contain the specified panel class Id and return the dock bar Id's.
RegisterPanel(PlugIn plugin,Type panelType,String caption,Icon icon)
You typically register your panel class in your plug-in's OnLoad function. This will register your custom call with Rhino, Rhino will create an instance of your class the first time your panel is created and embed this instance of your class in a panel container.
RegisterPanel(PlugIn plugIn,Type type,String caption,Icon icon, PanelType panelType)
Call once to register a panel type which will get dynamically created and embedded in a Rhino docking/floating location.
RegisterPanel(PlugIn plugIn,Type type,String caption,Assembly iconAssembly,String iconResourceId, PanelType panelType)
You typically register your panel class in your plug-in's OnLoad function. This will register your custom call with Rhino, Rhino will create an instance of your class the first time your panel is created and embed this instance of your class in a panel container.
