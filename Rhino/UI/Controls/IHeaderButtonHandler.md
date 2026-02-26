# IHeaderButtonHandler

IHeaderButtonHandler
IHeaderButtonHandler interface
This interface represents a handler for putting custom buttons on the header of IRhinoUiSection.

### Derived Classes:

Namespace: Rhino.UI.Controls

## Methods (4)

ButtonDetails(Int32 index,Bitmap iconOut,String sToolTipOut)
Implement this method to describe custom buttons on the section header. RDK calls this method continually increasing iIndex until it returns \e false
ButtonRect(Int32 index, Rectangle rectHeader)
Implement this method to get the rectangle of a button on the header window.
DeleteThis()
OnButtonClicked(Int32 index)
Implement this method to handle a button click.
