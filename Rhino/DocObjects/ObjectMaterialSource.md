# ObjectMaterialSource

ObjectMaterialSource
ObjectMaterialSource enum
Defines enumerated values for the source of material of single objects.

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 5.0
Values (3)
MaterialFromLayer = 0
use material assigned to layer.
MaterialFromObject = 1
use material assigned to object.
MaterialFromParent = 3
for objects with parents, like definition geometry in instance references and faces in polysurfaces, this value indicates the material definition should come from the parent. If the object does not have an obvious "parent", then treat it the same as material_from_layer.
