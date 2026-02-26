# PreviewSceneQuality

PreviewSceneQuality
PreviewSceneQuality enum
Quality levels when creating preview images

### Derived Classes:

Namespace: Rhino.Render
Available since: 5.1
Values (9)
RealtimeQuick = Low
Very fast preview. Typically using the internal OpenGL preview generator.
RefineFirstPass = Low
Low quality rendering for quick preview.
RefineSecondPass = Medium
Medium quality rendering for intermediate preview.
RefineThirdPass = Full
Full quality rendering (quality comes from user settings)
None = 0
No quality set.
Low = 1
Low quality rendering for quick preview.
Medium = 2
Medium quality rendering for intermediate preview.
IntermediateProgressive = 3
Intermediate update, always considered better quality than the previous IntermediateProgressive, but not as high as Full.
Full = 4
Full quality rendering (quality comes from user settings).
