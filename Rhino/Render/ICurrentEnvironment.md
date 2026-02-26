# ICurrentEnvironment

ICurrentEnvironment
ICurrentEnvironment interface

### Derived Classes:

Namespace: Rhino.Render

## Properties (5)

ForAnyUsage
ForBackground
Get or set the RenderEnvironment used as the 360 degree backdrop environment. If getting, None will be returned if the background mode is set to 'Solid Color' or 'Gradient' (i.e., not 'Environment'). If setting, passing None will not work because this environment usage can't be turned off.
ForBackground_CheckMode
ForLighting
Get or set the RenderEnvironment used as custom skylighting environment. If getting, None will be returned if the custom skylighting environment override is disabled. If setting, passing None will turn the custom skylighting environment override off but it will not actually set its id to null. Setting to a valid environment will also turn the custom skylighting environment override on.
ForReflectionAndRefraction
Get or set the RenderEnvironment used as custom reflection (and refraction) environment. If getting, None will be returned if the custom reflection override is disabled. If setting, passing None will turn the custom reflection environment override off but it will not actually set its id to null. Setting to a valid environment will also turn the custom reflection environment override on.
