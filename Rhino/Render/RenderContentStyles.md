# RenderContentStyles

RenderContentStyles
RenderContentStyles enum

### Derived Classes:

Namespace: Rhino.Render
Available since: 5.1
Values (13)
None = 0
No defined styles
TextureSummary = 0x0001
Texture UI includes an auto texture summary section. See AddAutoParameters().
QuickPreview = 0x0002
Editor displays an instant preview before preview cycle begins.
PreviewCache = 0x0004
Content's preview imagery can be stored in the preview cache.
ProgressivePreview = 0x0008
Content's preview imagery can be rendered progressively.
LocalTextureMapping = 0x0010
Texture UI includes an auto local mapping section for textures. See AddAutoParameters()
GraphDisplay = 0x0020
Texture UI includes a graph section.
NameTypeSection = 0x0800
Render content UI includes a 'Name' and 'Type' section.
SharedUI = 0x0040
OBSOLETE: The UI is always shared between render contents of the same type id.
Adjustment = 0x0080
Texture UI includes an adjustment section.
Fields = 0x0100
Render content uses fields to facilitate data storage and undo support. See Fields()
ModalEditing = 0x0200
Render content supports editing in a modal editor. OBSOLETE: All contents support modal editing.
DynamicFields = 0x0400
The render content's fields are dynamic. OBSOLETE: Dynamic fields can co-exist with static fields.
