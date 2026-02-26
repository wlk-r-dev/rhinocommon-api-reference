# RealtimeDisplayModeClassInfo

RealtimeDisplayModeClassInfo
RealtimeDisplayModeClassInfo class
Class information obligatory for registering RealtimeDisplayMode implementations.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

RealtimeDisplayModeClassInfo()
Initializes a new instance of the RealtimeDisplayModeClassInfo class

## Properties (6)

DontRegisterAttributesOnStart
Override and return True when you don't want your class info to cause display attributes to be registered with the system.
DrawOpenGl
Return True if the RealtimeDisplayMode draws its result using OpenGL. RenderWindow usage will then be skipped.
GUID
Get the RealtimeDisplayMode implementation GUID
Name
Get human-facing class description for RealtimeDisplayMode implementation. This string might show up in the Rhino UI.
RealtimeDisplayModeType
Get the type being registered.
RequiredDisplayTechnology
Override to return the display techonology your DisplayMode requires for the viewport to be running in.
