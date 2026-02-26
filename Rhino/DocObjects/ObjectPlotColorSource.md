# ObjectPlotColorSource

ObjectPlotColorSource
ObjectPlotColorSource enum
Defines enumerated values for the source of plotting/printing color of single objects.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0
Values (4)
PlotColorFromLayer = 0
use plot color assigned to layer.
PlotColorFromObject = 1
use plot color assigned to object.
PlotColorFromDisplay = 2
use display color.
PlotColorFromParent = 3
for objects with parents (like objects in instance references, use parent plot color) if no parent, treat as plot_color_from_layer.
