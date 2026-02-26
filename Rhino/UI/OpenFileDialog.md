# OpenFileDialog

OpenFileDialog
OpenFileDialog class
Similar to the System.Windows.Forms.OpenFileDialog, but with customized Rhino user interface.

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

OpenFileDialog()
Create a new open file dialog.

## Properties (7)

DefaultExt
The default file name extension. The returned string does not include the period.
FileName
Gets or sets a string containing the file name selected in the file dialog box.
FileNames
Gets the names of all of the selected files in the dialog box
Filter
Gets or sets the current file name filter string, which determines the choices that appear in the "Save as file type" or "Files of type" box in the dialog box. See System.Windows.Forms.FileDialog for details.
InitialDirectory
Gets or sets the initial directory displayed by the file dialog box.
MultiSelect
Gets or sets a value indicating whether the dialog box allows multiple files to be selected
Title
Gets or sets the file dialog box title.

## Methods (2)

ShowDialog()
ShowOpenDialog()
Show the actual dialog to allow the user to select a file.
