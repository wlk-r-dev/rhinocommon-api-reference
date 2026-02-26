# CrcRenderHashFlags

CrcRenderHashFlags
CrcRenderHashFlags enum

### Derived Classes:

Namespace: Rhino.Render
Available since: 6.2
Values (7)
Normal = 0
Normal render CRC; nothing is excluded.
ExcludeLinearWorkflow = 1
Linear Workflow color and texture changes are not included.
ExcludeLocalMapping = 2
Local mapping is excluded (only used by Textures).
ExcludeUnits = 4
Units are excluded (only used by Textures).
Reserved2 = 8
Reserved for future use
ForSimulation = ExcludeLinearWorkflow
Use this flag when simulating
ExcludeDocumentEffects = ExcludeLinearWorkflow | ExcludeUnits | Reserved2
Use this flag when you want to calculate the CRC independantly of any effect the document has on the content.
