# ObjectLinetypeSource

ObjectLinetypeSource
ObjectLinetypeSource enum
Defines enumerated values for the source of linetype of single objects.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0
Values (3)
LinetypeFromLayer = 0
use line style assigned to layer.
LinetypeFromObject = 1
use line style assigned to object.
LinetypeFromParent = 3
for objects with parents (like objects in instance references, use parent linetype) if not parent, treat as linetype_from_layer.
