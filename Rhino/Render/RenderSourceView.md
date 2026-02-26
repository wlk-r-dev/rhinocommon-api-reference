# RenderSourceView

RenderSourceView
RenderSourceView class
Helper class to get the correct view from the Render View Source settings. An instance of this class is supposed to be used with the using() {} construct.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

RenderSourceView(RhinoDoc doc)
Create a new RenderSourceView for the given doc. Note that this should be done with using(var rsv = new RenderSourceView(doc)) {} If the RenderSettings have the source view set to for instance a SnapShot this construct will ensure that the (active) view is set to the correct snapshot, and reverted back to the original once this instance goes out of scope.

## Methods (3)

Dispose()
Dispose(Boolean isDisposing)
GetViewInfo()
Get the ViewInfo as specified by the render source view settings.
