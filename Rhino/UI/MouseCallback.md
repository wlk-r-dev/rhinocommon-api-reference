# MouseCallback

MouseCallback
MouseCallback class
Used for intercepting mouse events in the Rhino views.

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

MouseCallback()
Initializes a new instance of the MouseCallback class

## Properties (1)

Enabled

## Methods (10)

OnEndMouseDown(MouseCallbackEventArgs e)
Called at the end of handling of a mouse down event in Rhino. All of the default Rhino mouse down functionality has already been executed unless a MouseCallback has set Cancel to True for the event arguments. You can tell if this is the case by inspecting the Cancel property in the event arguments parameter. Base class implementation of this function does nothing
OnEndMouseMove(MouseCallbackEventArgs e)
Called at the end of handling of a mouse move event in Rhino. All of the default Rhino mouse move functionality has already been executed unless a MouseCallback has set Cancel to True for the event arguments. You can tell if this is the case by inspecting the Cancel property in the event arguments parameter. Base class implementation of this function does nothing.
OnEndMouseUp(MouseCallbackEventArgs e)
Called at the end of handling of a mouse up event in Rhino. All of the default Rhino mouse down functionality has already been executed unless a MouseCallback has set Cancel to True for the event arguments. You can tell if this is the case by inspecting the Cancel property in the event arguments parameter. Base class implementation of this function does nothing
OnMouseDoubleClick(MouseCallbackEventArgs e)
OnMouseDown(MouseCallbackEventArgs e)
Called at the beginning of handling of a mouse down event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to True on the passed in event arguments Base class implementation of this function does nothing
OnMouseEnter(MouseCallbackEventArgs e)
OnMouseHover(MouseCallbackEventArgs e)
OnMouseLeave(MouseCallbackEventArgs e)
OnMouseMove(MouseCallbackEventArgs e)
Called at the beginning of handling of a mouse move event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to True on the passed in event arguments. Base class implementation of this function does nothing.
OnMouseUp(MouseCallbackEventArgs e)
Called at the beginning of handling of a mouse up event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to True on the passed in event arguments Base class implementation of this function does nothing
