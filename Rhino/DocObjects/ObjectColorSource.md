# ObjectColorSource

ObjectColorSource
ObjectColorSource enum
Defines enumerated values for the source of display color of single objects.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0
Values (4)
ColorFromLayer = 0
use color assigned to layer.
ColorFromObject = 1
use color assigned to object.
ColorFromMaterial = 2
use diffuse render material color.
ColorFromParent = 3
for objects with parents (like objects in instance references, use parent linetype) if no parent, treat as color_from_layer.
