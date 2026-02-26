# LinearWorkflow

LinearWorkflow
LinearWorkflow class
This is the interface to linear workflow settings.
**Inheritence: Rhino.Render.FreeFloatingBase→Rhino.Render.DocumentOrFreeFloatingBase→LinearWorkflow**


### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

LinearWorkflow()
Create a utility object not associated with any document.
LinearWorkflow(LinearWorkflow src)
Create a utility object not associated with any document from another object.

## Properties (8)

Hash
Linear workflow hash.
PostProcessFrameBuffer
Linear workflow post-process frame buffer enabled state.
PostProcessGamma
Linear workflow post-process gamma value.
PostProcessGammaOn
Linear workflow post-process gamma enabled state.
PostProcessGammaReciprocal
Reciprocal of linear workflow post-process gamma value.
PreProcessColors
Linear workflow pre-process colors enabled state.
PreProcessGamma
Linear workflow pre-process gamma value. This is currently the same as the post-process gamma value.
PreProcessTextures
Linear workflow pre-process textures enabled state.

## Methods (7)

BeginChange(ChangeContexts cc)
CopyFrom(FreeFloatingBase src)
Copy from another linear workflow object.
CopyFrom(FreeFloatingBase src)
Copy from another object
Dispose()
EndChange()
Equals(Object obj)
Compare two LinearWorkflow objects. They are considered equal if their hashes match.
GetHashCode()
Get hash code for this object. It is the Hash property cast to int.
