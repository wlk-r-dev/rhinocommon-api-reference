# AsyncRenderContext

AsyncRenderContext
AsyncRenderContext class
\ingroup rhino_render Inherit from AsyncRenderContext to be able to create asynchronous render engine implementations through RhinoCommon.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

AsyncRenderContext()

## Properties (3)

Cancel
If set to True rendering should be stopped. Is set to True only by StopRendering().
RenderThread
Holder for render thread, that gets set through StartRenderThread()
RenderWindow
Handle to the RenderWindow for the instance of this class. This is a convenience property for implementors to use.

## Methods (6)

DeleteThis()
Dispose()
Dispose(Boolean isDisposing)
JoinRenderThread()
Join the render thread, then set to null;
StartRenderThread(ThreadStart threadStart,String threadName)
Start a new render thread with given function.
StopRendering()
Override StopRendering if you need to do additional tasks besides having Cancel set to true. Note: you should always base.StopRendering() in your overriding implementation.
