# ObjectAttributes.ObjectFrameFlags

ObjectAttributes.ObjectFrameFlags
ObjectAttributes.ObjectFrameFlags enum

### Derived Classes:

Namespace: Rhino.DocObjects
Available since: 8.0
Values (3)
Standard = 0
Never returns unset plane. Will always calculate the plane even if nothing is stored.
IncludeScaleTransforms = 1
By default, the plane is orientation and rotation only. But scale transforms are stored if you need them.
ReturnUnset = 2
The object frame may be stored unset by default. If this is the case, and you want to know if it really is unset, this will tell you.
