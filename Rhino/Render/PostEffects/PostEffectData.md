# PostEffectData

PostEffectData
PostEffectData class
This is a wrapper around the data ('on', 'shown', 'state' parameters, etc.) of a post effect.

### Derived Classes:

Namespace: Rhino.Render.PostEffects
Available since: 8.0

## Properties (6)

Collection
Id
Returns the unique id of this post effect.
LocalName
Returns the localized name of this post effect.
On
The 'on' state of this post effect.
Shown
The 'shown' state of this post effect.
Type
Returns the type of this post effect.

## Methods (5)

DataCRC(UInt32 current_remainder)
Get a CRC representing the state of the entire post effect.
Dispose()
Dispose(Boolean disposing)
GetParameter(String param_name)
Get an arbitrary parameter from this post effect by its name. If the parameter is not known to the post effect, the method will fail. Returns a variant object if successful or None on failure.
SetParameter(String param_name,Object param_value)
Set an arbitrary parameter to the post effect by its name. If the parameter is not known to the post effect, the method will fail. Returns True if successful or False on failure.
