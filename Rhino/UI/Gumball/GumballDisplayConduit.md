# GumballDisplayConduit

GumballDisplayConduit
GumballDisplayConduit class

### Derived Classes:

Namespace: Rhino.UI.Gumball

## Constructors (2)

GumballDisplayConduit()
GumballDisplayConduit(ActiveSpace space)

## Properties (8)

BaseGumball
Starting location.
Enabled
Gumball
GumballTransform
The gumball transformation is the transformation calculated by comparing the current gumball to the starting BaseGumball.
InRelocate
PickResult
The initial mouse down event sets PickResult.
PreTransform
The pre-transform is a transformation that needs to be applied before the gumball transformation.
TotalTransform
The total transformation is GumballTransform * PreTransform.

## Methods (8)

CheckShiftAndControlKeys()
Dispose()
Dispose(Boolean disposing)
PickGumball(PickContext pickContext,GetPoint getPoint)
SetBaseGumball(GumballObject gumball, GumballAppearanceSettings appearanceSettings)
Contents of the gumball are copied to the base gumball of this class.
SetBaseGumball(GumballObject gumball)
Contents of the gumball are copied to the base gumball of this class.
UpdateGumball(Plane frame)
UpdateGumball(Point3d point, Line worldLine)
