# ComponentOrders

ComponentOrders
ComponentOrders enum
Pixel component order for channels in the RenderWindow and PostEffects.

### Derived Classes:

Namespace: Rhino.Render
Available since: 7.0
Values (9)
Irrelevant = 0x00
Used in single-value channels.
RGBA = 0x01
This is the default (to match Rhino 5)
ARGB = 0x02
ARGB component order
RGB = 0x03
This will only access 3 components, even in the case of the RGBA channel
BGR = 0x04
This will only access 3 components, even in the case of the RGBA channel.
ABGR = 0x05
ABGR component order
BGRA = 0x06
BGRA component order
XYZ = RGB
For readability when using the Normal XYZ channel. Same as RGB
ZYX = BGR
For readability when using the Normal XYZ channel. Same as BGR
