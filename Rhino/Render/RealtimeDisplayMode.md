# RealtimeDisplayMode

RealtimeDisplayMode
RealtimeDisplayMode class
Base class for implementing real-time display modes in .NET. Pay special attention that in StartRenderer the RenderWindow.SetSize() function is called if the implementation relies on the RenderWindow to do the drawing to the viewport. If i.e. OpenGL is used to draw render results to the viewport then SetSize() doesn't have to be called, nor should the implementation then access channels on the RenderWindow, as those then don't exist. For OpenGL-based drawing the RenderWindow is used as a container for ViewInfo management, nothing else.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

RealtimeDisplayMode()

## Properties (5)

LinearWorkflow
Returns the LinearWorkflow data for this realtime display mode.
Locked
MaxPasses
Paused
PostEffectsOn

## Methods (40)

CaptureProgress()
Override to communicate the progress of a capture.
ComputeViewportCrc(ViewInfo view)
Compute viewport CRC for the given ViewInfo
CreateWorld(RhinoDoc doc, ViewInfo viewInfo, DisplayPipelineAttributes displayPipelineAttributes)
Implement if you need to handle the initial CreateWorld call initiated by the display pipeline system. Note that this is not the same as the CreateWorld call in Rhino.Render.ChangeQueue.ChangeQueue, although related.
DrawOpenGl()
GetRealtimeViewport(IntPtr realtimeViewport,Boolean create)
Retrieve RealtimeDisplayMode instance. If create is set to true then a new instance is created if not found, None is returned for false.
GetRealtimeViewport(IntPtr realtimeViewport)
Retrieve RealtimeDisplayMode instance that the IntPtr refers to.
GetRenderSize(Int32 width,Int32 height)
Get the current render resolution for the running render session.
GetView()
Get ViewInfo that has been registered with this RealtimeDisplayMode instance.
HudAllowEditMaxPasses()
Override to allow maximum pass editing. By default disabled.
HudCustomStatusText()
Override to display status of the render engine.
HudLastRenderedPass()
Override to communicate the last completed pass. Can be shown in the HUD
HudMaximumPasses()
Override to communicate the maximum passes count currently in use for the render session. Can be shown in the HUD
HudProductName()
Override to return the name of your product. This will be printed in the HUD.
HudRendererLocked()
Implement to support locking in the viewport
HudRendererPaused()
Implement to support pausing and resuming in the viewport
HudShow()
Override if you want to hide the HUD. Shown by default
HudShowControls()
Show control buttons on the realtime display HUD. By default these are shown, override this function and return False if HUD controls aren't needed.
HudShowCustomStatusText()
Override to show status text in HUD. By default disabled.
HudShowMaxPasses()
Override to show maximum passes in HUD. By default disabled.
HudShowPasses()
Override to show current pass in HUD. By default disabled.
HudStartTime()
IsCompleted()
Implement to tell if your render engine has completed a frame for drawing into the viewport
IsFrameBufferAvailable(ViewInfo view)
Implement to tell the render pipeline that a framebuffer is ready
IsRendererStarted()
Override to tell the started state of your render engine.
LastRenderedPass()
Implement to communicate last completed pass to the underlying system.
OnRenderSizeChanged(Int32 width,Int32 height)
Override to restart your render engine
OpenGlVersion()
PostConstruct()
Override PostConstruct if you need to initialize where the underlying RealtimeDisplayMode is available. The connection is made right after RealtimeDisplayMode has been instantiated, but just before PostConstruct is called. For instance finding out OpenGL information can be done in PostConstruct.
RegisterDisplayModes(PlugIn plugin)
Find and register classes that derive from RealtimeDisplayMode from the given plug-in.
RegisterDisplayModes(Assembly assembly,Guid pluginId)
Find and register classes that derive from RealtimeDisplayMode from the given plug-in. The plug-in is found in the given assembly
RemoveRealtimeViewport(IntPtr realtimeViewport)
Remove RealtimeDisplayMode instance from internal dictionary.
SetUseDrawOpenGl(Boolean use)
During run-time change whether to use OpenGL drawing of results or not. For instance offline rendering (viewcapture* with different resolution than viewport) could use RenderWindow instead of direct OpenGL drawing.
SetView(ViewInfo view)
Set ViewInfo for this RealtimeDisplayMode instance.
ShowCaptureProgress()
Override if you want to i.e. hide the progress dialog for capture progress.
ShutdownRenderer()
Override to shutdown your render engine
SignalRedraw()
Use to signal the underlying pipeline a redraw is wanted. This can be used for instance when a renderer has completed a pass which should be updated in the associated viewport.
StartRenderer(Int32 w,Int32 h, RhinoDoc doc, ViewInfo view, ViewportInfo viewportInfo,Boolean forCapture, RenderWindow renderWindow)
Override to start your render engine. Note that before using the RenderWindow you *must* call SetSize to properly initialize the underlying DIB.
UnregisterDisplayModes(PlugIn plugin)
UnregisterDisplayModes(Assembly assembly,Guid pluginId)
UseFastDraw()
Implement and return True if you want the display pipeline to not wait for IsFramebufferAvailable during the MiddleGround draw phase. This will also tell the pipeline to draw a complete middleground pass in OpenGL.
