# IPanel

IPanel
IPanel interface
Implement this interface when you want to be notified of when a panel is shown, hidden or closed.

### Derived Classes:

Namespace: Rhino.UI

## Methods (3)

PanelClosing(UInt32 documentSerialNumber,Boolean onCloseDocument)
PanelHidden(UInt32 documentSerialNumber, ShowPanelReason reason)
PanelShown(UInt32 documentSerialNumber, ShowPanelReason reason)
