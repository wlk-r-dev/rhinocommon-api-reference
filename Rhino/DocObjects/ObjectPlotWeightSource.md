# ObjectPlotWeightSource

ObjectPlotWeightSource
ObjectPlotWeightSource enum
Defines enumerated values for the source of plotting/printing weight of single objects.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0
Values (3)
PlotWeightFromLayer = 0
use plot color assigned to layer.
PlotWeightFromObject = 1
use plot color assigned to object.
PlotWeightFromParent = 3
for objects with parents (like objects in instance references, use parent plot color) if no parent, treat as plot_color_from_layer.
