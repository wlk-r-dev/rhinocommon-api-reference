# IPanelsService

IPanelsService
IPanelsService interface
For internal use, the IPanels service is implemented in RhinoWindows or RhinoMac as appropriate and handles the communication with core Rhino

### Derived Classes:

Namespace: Rhino.UI

## Methods (13)

CreateDockBar(Object options)
DestroyNativeWindow(Object host,Object nativeObject,Boolean disposeOfNativeObject)
DockBarIdInUse(Guid barId)
DockBarIsVisible(Guid barId)
FactoryResetSettings()
Float(Guid barId,Point point)
ResizeFloating(Guid barId,Size size)
SetF1Hook(Object nativeObject,EventHandler hook)
ShowDockBar(Guid barId,Boolean show)
StartDraggingDockBar(Guid barId,Point mouseDownPoint,Point screenStartPoint)
SupportedType(Type type,String exceptionMessage)
ToggleDocking(Guid barId)
UnhookDeleteAndDestroyDockBar(Guid id)
