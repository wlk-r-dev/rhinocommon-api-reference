# ICurrentEnvironment_Get

ICurrentEnvironment_Get
ICurrentEnvironment_Get interface

### Derived Classes:

Namespace: Rhino.Render

## Properties (4)

ForBackground
Get the RenderEnvironment used as the 360 degree backdrop environment. Null will be returned if the background mode is set to 'Solid Color' or 'Gradient' (i.e., not 'Environment').
ForBackground_CheckMode
ForLighting
Get the RenderEnvironment used as custom skylighting environment. Null will be returned if the custom skylighting environment override is disabled.
ForReflectionAndRefraction
Get the RenderEnvironment used as custom reflection (and refraction) environment. Null will be returned if the custom reflection override is disabled.
