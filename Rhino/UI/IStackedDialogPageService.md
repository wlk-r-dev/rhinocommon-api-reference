# IStackedDialogPageService

IStackedDialogPageService
IStackedDialogPageService interface
For internal use, the IStackedDialogPageService service is implemented in RhinoWindows or RhinoMac as appropriate and handles the communication with core Rhino

### Derived Classes:

Namespace: Rhino.UI

## Methods (8)

GetImageHandle(Icon icon,Boolean canBeNull)
Convert image to platform specific unmanaged pointer
GetImageHandle(Image image,Boolean canBeNull)
Convert image to platform specific unmanaged pointer
GetNativePageWindow(Object nativeWindowObject,Boolean isRhinoPanel,Boolean applyPanelStyles,Object host)
Get the unmanaged pointer associated with the pages content control
GetNativePageWindow(Object pageObject,Boolean isRhinoPanel,Boolean applyPanelStyles,Object nativeWindowObject,Object host)
Get the unmanaged pointer associated with the pages content control
NativeHandle(Object host)
Gets the native window handle associated with the host object if there is one.
RedrawPageControl(Object pageControl)
Redraw the specified control.
SetNativeParent(IntPtr hwndParent,Object host)
Sets the parent on a host returned from GetNativePageWindow
TryGetControlMinimumSize(Object controlObject,SizeF size)
Get the minimum size associated with a control object
