# PostEffectCollection

PostEffectCollection
PostEffectCollection class
Represents the collection of post effects in render settings.
**Inheritence: Rhino.Render.FreeFloatingBase→Rhino.Render.DocumentOrFreeFloatingBase→PostEffectCollection**


### Derived Classes:

Namespace: Rhino.Render.PostEffects

## Constructors (2)

PostEffectCollection()
Create a utility object not associated with any document
PostEffectCollection(PostEffectCollection c)
Create a utility object not associated with any document from another object

## Methods (10)

BeginChange(ChangeContexts cc)
CopyFrom(FreeFloatingBase src)
CopyFrom(FreeFloatingBase src)
Copy from another object
Dispose()
EndChange()
GetEnumerator()
GetSelectedPostEffect(PostEffectType type,Guid id)
Gets the selected post effect for a certain type into 'id'. Returns True if successful or False if the selection information could not be found.
MovePostEffectBefore(Guid id_move,Guid id_before)
Move a post effect before another post effect in the list. Param 'id_move' is the id of the post effect to move. Param 'id_before' is the id of a post effect before which the post effect should be moved. If this is Guid.Empty, the post effect is moved to the end of the list. If the post effect identified by 'id_before' is not found, the method will fail. Returns True if successful, else false.
PostEffectDataFromId(Guid id)
Get a post effect data for an id.
SetSelectedPostEffect(PostEffectType type,Guid id)
Sets the selected post effect for a certain type.
