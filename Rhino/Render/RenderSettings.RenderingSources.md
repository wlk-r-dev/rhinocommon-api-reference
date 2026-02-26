# RenderSettings.RenderingSources

RenderSettings.RenderingSources
RenderSettings.RenderingSources enum
Rendering source (render directly from a NamedView or Snapshot)

### Derived Classes:

Namespace: Rhino.Render
Available since: 6.1
Values (4)
ActiveViewport = 0
Get the rendering view from the currently active viewport (as in all previous versions of Rhino)
SpecificViewport = 1
Get the rendering view from the named viewport (see NamedViewport below)
NamedView = 2
Get the rendering view from a specific named view (see NamedView below)
SnapShot = 3
Before rendering, restore the Snapshot specified in Snapshot below, then render.
