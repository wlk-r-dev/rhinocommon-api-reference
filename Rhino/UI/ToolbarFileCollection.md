# ToolbarFileCollection

ToolbarFileCollection
ToolbarFileCollection class
Represents a collection of Rhino toolbars, or .RUI, files.

### Derived Classes:

Namespace: Rhino.UI
Available since: 5.0

## Properties (4)

Count
Get tne number of open toolbar files.
Item
Gets an open toolbar file by index.
MruSidebarIsVisible
Returns True if the most-recently-used sizebar is visible.
SidebarIsVisible
Returns True if the sizebar is visible.

## Methods (4)

FindByName(String name,Boolean ignoreCase)
Gets an open toolbar file by name, or alias.
FindByPath(String path)
Gets an open toolbar by full path.
GetEnumerator()
Gets a toolbar file enumerator.
Open(String path)
Opens a toolbar file.
