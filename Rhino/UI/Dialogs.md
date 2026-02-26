# Dialogs

Dialogs
Dialogs class

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

Dialogs()
Initializes a new instance of the Dialogs class

## Methods (38)

KillSplash()
Destroy the splash screen if it is being displayed.
SetCustomColorDialog(EventHandler<GetColorEventArgs> handler)
ShowAboutDialog(Boolean forceSimpleDialog)
ShowCheckListBox(String title,String message,IList items, IList<bool> checkState)
Displays Rhino's check list box.
ShowColorDialog(Color4f color,Boolean allowAlpha)
Displays the standard modal color picker dialog for floating point colors.
ShowColorDialog(Color color,Boolean includeButtonColors,String dialogTitle, NamedColorList namedColorList)
Display Rhino's color selection dialog.
ShowColorDialog(Color color,Boolean includeButtonColors,String dialogTitle)
Display Rhino's color selection dialog.
ShowColorDialog(Color color)
Display Rhino's color selection dialog.
ShowColorDialog(Object parent,Color4f color,Boolean allowAlpha, NamedColorList namedColorList, OnColorChangedEvent colorCallback)
Displays the standard modal color picker dialog for floating point colors.
ShowColorDialog(Object parent,Color4f color,Boolean allowAlpha, OnColorChangedEvent colorCallback)
Displays the standard modal color picker dialog for floating point colors.
ShowColorDialog(Object parent,Color4f color,Boolean allowAlpha)
Displays the standard modal color picker dialog for floating point colors.
ShowColorDialog(IWin32Window parent,Color4f color,Boolean allowAlpha)
Displays the standard modal color picker dialog for floating point colors.
ShowComboListBox(String title,String message,IList items)
Displays Rhino's combo list box.
ShowContextMenu(IEnumerable<string> items,Point screenPoint, IEnumerable<int> modes)
Creates an ETO ContextMenu from an array of strings. Use the modes array to enable/disable menu items
ShowEditBox(String title,String message,String defaultText,Boolean multiline,String text)
Displays Rhino's string edit box.
ShowLayerMaterialDialog(RhinoDoc doc, IEnumerable<int> layerIndices)
Show a modal dialog to edit the material in the layer specified in layerIndices.
ShowLineTypes(String title,String message, RhinoDoc doc,Guid selectedLineTypeId)
ShowLineTypes(String title,String message, RhinoDoc doc)
Displays Rhino's LineType list box.
ShowListBox(String title,String message,IList items,Object selectedItem)
Displays Rhino's list box.
ShowListBox(String title,String message,IList items)
Displays Rhino's list box.
ShowMessage(Object parent,String message,String title, ShowMessageButton buttons, ShowMessageIcon icon, ShowMessageDefaultButton defaultButton, ShowMessageOptions options, ShowMessageMode mode)
Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.
ShowMessage(String message,String title, ShowMessageButton buttons, ShowMessageIcon icon)
Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.
ShowMessage(String message,String title)
Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.
ShowMessageBox(String message,String title,MessageBoxButtons buttons,MessageBoxIcon icon)
Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.
ShowMessageBox(String message,String title)
Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.
ShowMultiListBox(String title,String message, IList<string> items, IList<string> defaults)
Displays Rhino's multiple selection list box.
ShowNumberBox(String title,String message,Double number,Double minimum,Double maximum)
Displays Rhino's number edit box.
ShowNumberBox(String title,String message,Double number)
Displays Rhino's number edit box.
ShowPrintWidths(String title,String message,Double selectedWidth)
Shows the print widths dialogs
ShowPrintWidths(String title,String message)
Shows the print widths dialogs
ShowPropertyListBox(String title,String message, List<KeyValuePair<string, string>> items)
Displays Rhino's property list box.
ShowPropertyListBox(String title,String message,IList items, IList<string> values)
Displays Rhino's property list box.
ShowSelectLayerDialog(Int32 layerIndex,String dialogTitle,Boolean showNewLayerButton,Boolean showSetCurrentButton,Boolean initialSetCurrentState)
Displays Rhino's single layer selection dialog.
ShowSelectLinetypeDialog(Int32 linetypeIndex,Boolean displayByLayer)
Displays Rhino's single linetype selection dialog.
ShowSelectMultipleLayersDialog(IEnumerable<int> defaultLayerIndices,String dialogTitle,Boolean showNewLayerButton,Int32[] layerIndices)
ShowSemiModal(Form form)
Show a windows form that is modal in the sense that this function does not return until the form is closed, but also allows for interaction with other elements of the Rhino user interface.
ShowSunDialog(Sun sun)
Show the modal sun dialog.
ShowTextDialog(String message,String title)
Display a text dialog similar to the dialog used for the "What" command.
