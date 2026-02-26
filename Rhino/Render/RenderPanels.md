# RenderPanels

RenderPanels
RenderPanels class
This class is used to extend the standard Render user interface

### Derived Classes:

Namespace: Rhino.Render

## Methods (4)

FromRenderSessionId(PlugIn plugIn,Type panelType,Guid renderSessionId)
Get the instance of a render panel associated with a specific render session, this is useful when it is necessary to update a control from a <b>RenderPipeline</b>
RegisterPanel(PlugIn plugin, RenderPanelType renderPanelType,Type panelType,Guid renderEngineId,String caption,Boolean alwaysShow,Boolean initialShow, ExtraSidePanePosition pos)
Register custom render user interface with Rhino. This should only be done in <b>RenderPlugIn.RegisterRenderPanels</b> . Panels registered after <b>RenderPlugIn.RegisterRenderPanels</b> is called will be ignored.
RegisterPanel(PlugIn plugin, RenderPanelType renderPanelType,Type panelType,Guid renderEngineId,String caption,Boolean alwaysShow,Boolean initialShow)
Register custom render user interface with Rhino. This should only be done in <b>RenderPlugIn.RegisterRenderPanels</b> . Panels registered after <b>RenderPlugIn.RegisterRenderPanels</b> is called will be ignored.
RegisterPanel(PlugIn plugin, RenderPanelType renderPanelType,Type panelType,String caption,Boolean alwaysShow,Boolean initialShow)
Register custom render user interface with Rhino. This should only be done in <b>RenderPlugIn.RegisterRenderPanels</b> . Panels registered after <b>RenderPlugIn.RegisterRenderPanels</b> is called will be ignored.
