# RenderTabs

RenderTabs
RenderTabs class

### Derived Classes:

Namespace: Rhino.Render

## Methods (5)

FromRenderSessionId(PlugIn plugIn,Type tabType,Guid renderSessionId)
Get the instance of a render tab associated with a specific render session, this is useful when it is necessary to update a control from a <b>RenderPipeline</b>
RegisterTab(PlugIn plugin,Type tabType,Guid renderEngineId,String caption, Icon icon)
RegisterTab(PlugIn plugin,Type tabType,String caption, Icon icon)
Register custom render user interface with Rhino. This should only be done in <b>RenderPlugIn.RegisterRenderTabs</b> . Panels registered after <b>RenderPlugIn.RegisterRenderTabs</b> is called will be ignored. If the class includes a public method "void DoHelp()" the method will get called when F1 is pressed and the custom tab is active.
SessionIdFromTab(Object tab)
Get the render session id that created the specified tab object. Only applies to tabs in the context of a render window, not other contexts like Rhino Options or View Properties. It actually returns the identifier associated with the side pane UI which is typically the same as the render session id.
SidePaneUiIdFromTab(Object tab)
Get the id of the side pane UI that a tab is in.
