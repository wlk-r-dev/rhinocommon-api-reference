# SafeFrame

SafeFrame
SafeFrame class
Safe frame
**Inheritence: Rhino.Render.FreeFloatingBase→Rhino.Render.DocumentOrFreeFloatingBase→SafeFrame**


### Derived Classes:

Namespace: Rhino.Render

## Constructors (3)

SafeFrame()
Create a utility object not associated with any document
SafeFrame(RhinoDoc doc)
Create the SafeFrame object which is associated with the document
SafeFrame(SafeFrame sf)
Create a utility object not associated with any document from another object

## Properties (12)

ActionFrameLinked
Action Frame Linked, On = Use the same scale for X and Y. Off = use different scales for X and Y.
ActionFrameOn
Turn on the user specified action area, which shown with blue frames.
ActionFrameXScale
Action Frame X-scale. This value should be in the range 0..1 but it is not clamped. It is displayed in the UI in the range 0..100.
ActionFrameYScale
Action Frame Y-scale. This value should be in the range 0..1 but it is not clamped. It is displayed in the UI in the range 0..100.
Enabled
Determines whether the safe-frame is enabled.
FieldsOn
Show the 4 by 3 field grid in the safe-frame.
LiveFrameOn
Turn on the live area, which shows the size of the rendered view as a yellow frame in the viewport.
PerspectiveOnly
Show the safe-frame only in perspective views.
TitleFrameLinked
Title Frame Linked, On = Use the same scale for X and Y. Off = use different scales for X and Y.
TitleFrameOn
Show a user specified title area frame in orange.
TitleFrameXScale
Title Frame X-scale. This value should be in the range 0..1 but it is not clamped. It is displayed in the UI in the range 0..100.
TitleFrameYScale
Title Frame Y-scale. This value should be in the range 0..1 but it is not clamped. It is displayed in the UI in the range 0..100.

## Methods (5)

BeginChange(ChangeContexts cc)
CopyFrom(FreeFloatingBase src)
CopyFrom(FreeFloatingBase src)
Copy from another object
Dispose()
EndChange()

## Events (1)

Changed
This event is raised when a SafeFrame property value is changed.
