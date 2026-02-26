# IRhinoUiDialogService

IRhinoUiDialogService
IRhinoUiDialogService interface
Used by Rhino.UI.Dialogs to access generic Eto dialogs from Rhino Common

### Derived Classes:

Namespace: Rhino.UI

## Methods (16)

DetectColorScheme(Boolean defaultLightMode,Boolean defaultDarkMode)
IconFromResourceId(Assembly iconAssembly,String iconResourceId)
SetToDefaultColorScheme(Boolean dark)
ShowCheckListBox(String title,String message,IList items, IList<bool> checkState)
ShowComboListBox(String title,String message,IList items)
ShowEditBox(String title,String message,String defaultText,Boolean multiline,String text)
ShowLineTypes(String title,String message, RhinoDoc doc,Guid selectedLinetypeId)
ShowLineTypes(String title,String message, RhinoDoc doc)
ShowListBox(String title,String message,IList items,Object selectedItem)
ShowMultiListBox(IList<string> items,String message,String title, IList<string> defaults)
ShowNumberBox(String title,String message,Double number,Double minimum,Double maximum)
ShowPopupMenu(String[] arrItems,Int32[] arrModes,Int32? screenPointX,Int32? screenPointY)
ShowPrintWidths(String title,String message,Double selectedWidth)
ShowPrintWidths(String title,String message)
ShowPropertyListBox(String title,String message, List<KeyValuePair<string,string>> items)
ShowPropertyListBox(String title,String message,IList items, IList<string> values)
