# LightManagerSupport

LightManagerSupport
LightManagerSupport class
Base class for implementing custom light managers in .NET

### Derived Classes:

Namespace: Rhino.Render

## Constructors (1)

LightManagerSupport()
Default constructor

## Methods (17)

DeleteLight(RhinoDoc doc,Light light,Boolean bUndelete)
Delete light
GetLights(RhinoDoc doc, ref LightArray light_array)
Get all the lights that are associated to the light manager. The lights are added to the LightArray parameter passed to the GetLights method
GetLightSolo(RhinoDoc doc,Guid uuid_light)
Returns the value of "ON_LIght::m_bOn" if the light is in solo storage, or False if not in solo storage (ie - this is the checkbox state on the light manager dialog)
GroupLights(RhinoDoc doc, ref LightArray light_array)
Creates a new group with the lights
LightDescription(RhinoDoc doc,Light light)
Gets the string representation of the light description
LightFromId(RhinoDoc doc,Guid uuid,Light light)
Get Rhino.Geometry.Light object associated to Guig uuid
LightsInSoloStorage(RhinoDoc doc)
Returns the number of lights in solo storage - any number other than 0 means "in solo mode"
ModifyLight(RhinoDoc doc,Light light)
Modify properties of the light
ObjectSerialNumberFromLight(RhinoDoc doc,Light light)
Get the object serial number of the light
OnCustomLightEvent(RhinoDoc doc, LightMangerSupportCustomEvent le,Light light)
Generates LightMangerSupportCustomEvent: light_added, light_deleted, light_undeleted, light_modified, light_sorted, The event triggers a Light table event that the rdk lightmanager listens too
OnEditLight(RhinoDoc doc, ref LightArray light_array)
The default implementation of OnEditLight selects the lights and opens the Lights Properties page
PluginId()
The Guid of the plugin
RegisterLightManager(PlugIn plugin)
Find and register classes that derive from LightManagerSupport from the given plug-in.
RegisterProviders(Assembly assembly,Guid pluginId)
Find and register classes that derive from RealtimeDisplayMode from the given plug-in. The plug-in is found in the given assembly
RenderEngineId()
The Guid of the render engine
SetLightSolo(RhinoDoc doc,Guid uuid_light,Boolean bSolo)
First checks to see if we are in "solo mode" - which means that there are any lights that respond "true" to IsInSoloStorage. If in solo mode: If bSolo = true Sets this light on. If bSolo = false If this is the last light "on", forces all lights out of solo mode. If there are other lights on, turns this light off. If not in solo mode: If bSolo = true Forces all lights into solo storage and sets this light on. If bSolo = false This shouldn't happen. Will cause an ASSERT
UnGroup(RhinoDoc doc, ref LightArray light_array)
UnGroups the lights
