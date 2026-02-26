# RenderWindow.Channel

RenderWindow.Channel
RenderWindow.Channel class

### Derived Classes:

Namespace: Rhino.Render

## Properties (3)

Height
Return the channel height.
Id
Return the channel id.
Width
Return the channel width.

## Methods (12)

AddValue(Int32 x,Int32 y,Color4f value)
Add value to existing values at point x, y. If x or y are out of range, the function will fail and may crash Rhino.
Clone()
Return a clone of the channel.
Dispose()
Dispose(Boolean disposing)
GetMinMaxValues(Single min,Single max)
Get the minimum and maximum values in the channel. The channel's minimum value. The channel's maximum value.
GetValue(Int32 x,Int32 y,ComponentOrders componentOrder,Single[] values)
Get values from the channel.
GetValues(Rectangle rectangle,Int32 stride,ComponentOrders componentOrder,Single[] values)
Get a rectangle of values from the channel. The input parameters are checked for validity. If the rectangle is not fully inside the frame buffer, the function will fail.
PixelSize()
Returns the size of the data in one pixel in the channel. For RDK standard channels, this value is always sizeof(float). For the special chanRGBA collective channel, this value is 4 * sizeof(float).
SetValue(Int32 x,Int32 y,Color4f value)
If x or y are out of range, the function will fail and may crash Rhino.
SetValue(Int32 x,Int32 y,Single value)
Assignto a pixel at coordinate (,).
SetValues(Rectangle rectangle, Size bufferResolution, PixelBuffer colorBuffer)
Set a pixel buffer
SetValuesFlipped(Rectangle rectangle, Size bufferResolution, PixelBuffer colorBuffer)
Set a pixel buffer y-flipped.
