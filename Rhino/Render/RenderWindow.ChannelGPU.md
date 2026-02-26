# RenderWindow.ChannelGPU

RenderWindow.ChannelGPU
RenderWindow.ChannelGPU class

### Derived Classes:

Namespace: Rhino.Render

## Properties (1)

DisplayTechnology
Return the type of API used for this channel's texture handle.

## Methods (11)

Clone()
Return a clone of the channel.
Close()
Close the channel.
CopyTo(Channel channel)
Copy the channel to a 'CPU' channel.
Dispose()
Dispose of the channel.
Height()
Return the channel height.
Id()
Return the channel id.
PixelSize()
Return the size of one pixel's data in the channel.
TextureHandle()
Return the channel's texture handle.
TextureHandleMetal()
Return the channel's Metal texture handle (id<MTLTexture>) as an IntPtr. If there isn't one, IntPtr.Zero will be returned. The ChannelGPU.DisplayTechnology property will indicate which type of texture is stored in the channel. The IntPtr can be turned back into an Objective-C id<MTLTexture> using id<MTLTexture> texture = CFBridgingRelease(ptr);
TextureHandleOpenGL()
Return the channel's OpenGL texture handle. If there isn't one, a value of 0 will be returned. The ChannelGPU.DisplayTechnology property will indicate which type of texture is stored in the channel.
Width()
Return the channel width.
