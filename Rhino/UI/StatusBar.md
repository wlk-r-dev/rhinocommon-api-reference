# StatusBar

StatusBar
StatusBar class
Contains static methods to control the application status bar.

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

StatusBar()
Initializes a new instance of the StatusBar class

## Methods (13)

ClearMessagePane()
Removes the message from the message pane.
HideProgressMeter()
Ends, or hides, Rhino's status bar progress meter.
HideProgressMeter(UInt32 docSerialNumber)
Ends, or hides, Rhino's status bar progress meter.
SetDistancePane(Double distance)
Sets the distance pane to a distance value.
SetMessagePane(String message)
Sets the message pane to a message.
SetNumberPane(Double number)
Sets the number pane to a number value
SetPointPane(Point3d point)
Sets the point pane to a point value.
ShowProgressMeter(Int32 lowerLimit,Int32 upperLimit,String label,Boolean embedLabel,Boolean showPercentComplete)
Starts, or shows, Rhino's status bar progress meter.
ShowProgressMeter(UInt32 docSerialNumber,Int32 lowerLimit,Int32 upperLimit,String label,Boolean embedLabel,Boolean showPercentComplete)
Starts, or shows, Rhino's status bar progress meter.
UpdateProgressMeter(Int32 position,Boolean absolute)
Sets the current position of Rhino's status bar progress meter.
UpdateProgressMeter(String label,Int32 position,Boolean absolute)
Sets the label and current position of Rhino's status bar progress meter.
UpdateProgressMeter(UInt32 docSerialNumber,Int32 position,Boolean absolute)
Sets the current position of Rhino's status bar progress meter.
UpdateProgressMeter(UInt32 docSerialNumber,String label,Int32 position,Boolean absolute)
Sets the label and current position of Rhino's status bar progress meter.
