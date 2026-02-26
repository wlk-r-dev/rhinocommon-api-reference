# RuiUpdateUi

RuiUpdateUi
RuiUpdateUi class
**Inheritence: EventArgs→RuiUpdateUi**


### Derived Classes:

Namespace: Rhino.UI

## Properties (10)

Checked
Set to True to enable menu item or False to check menu item
Enabled
Set to True to enable menu item or False to disable menu item
FileId
Id of the RUI file that owns this menu item
MenuHandle
Windows menu handle of menu that contains this item
MenuId
Id of the menu that owns this menu item
MenuIndex
Zero based index of item in the Windows menu
MenuItemId
Id of the menu item that owns this menu item
RadioChecked
Set to True to enable menu item or False to check menu item
Text
Menu item text
WindowsMenuItemId
Windows menu item ID

## Methods (2)

RegisterMenuItem(Guid file,Guid menu,Guid item, UpdateMenuItemEventHandler callBack)
Register menu item update delegate
RegisterMenuItem(String fileId,String menuId,String itemId, UpdateMenuItemEventHandler callBack)
Register menu item update delegate
