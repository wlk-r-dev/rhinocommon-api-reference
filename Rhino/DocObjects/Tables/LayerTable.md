# LayerTable

LayerTable
LayerTable class
**Inheritence: Rhino.FileIO.CommonComponentTable<T>→RhinoDocCommonTable<Layer>→LayerTable**


### Derived Classes:

Namespace: Rhino.DocObjects.Tables

## Properties (10)

ActiveCount
Returns number of layers in the layer table, excluding deleted layers.
ComponentType
ComponentType
Returns the actual component type of a table.
Count
Returns number of layers in the layer table, including deleted layers.
Count
Returns the count of all items, including deleted ones.
CurrentLayer
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted. Returns reference to the current layer. Note that this reference may become invalid after a call to AddLayer().
CurrentLayerIndex
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted. Returns: Zero based layer table index of the current layer.
Document
Document that owns this table.
Document
Document that owns this table.
Item
Conceptually, the layer table is an array of layers. The operator[] can be used to get individual layers. A layer is either active or deleted and this state is reported by Layer.IsDeleted.

## Methods (52)

Add()
Adds a new layer with default definition to the layer table.
Add(Layer layer)
Adds a new layer with specified definition to the layer table.
Add(String layerName,Color layerColor)
Adds a new layer with specified definition to the layer table.
AddPath(String layerPath,Color layerColor)
Adds all of the layer in the specified layer path, beginning with the root. Layer paths contain one or more valid layers names, with each name separated by <b>ModelComponent.NamePathSeparator</b> . For example, "Grandfather::Father::Son".
AddPath(String layerPath)
Adds all of the layer in the specified layer path, beginning with the root. Layer paths contain one or more valid layers names, with each name separated by <b>ModelComponent.NamePathSeparator</b> . For example, "Grandfather::Father::Son".
AddReferenceLayer()
Adds a new reference layer with default definition to the layer table. Reference layers are not saved in files.
AddReferenceLayer(Layer layer)
Adds a new reference layer with specified definition to the layer table Reference layers are not saved in files.
Clear()
Marks all items as deleted.
CreateLayer(Layer newLayer, LayerType layerType,UInt32 worksessionReferenceModelSerialNumber,UInt32 linkedInstanceDefinitionSerialNumber)
Basic tool used by the add layer methods.
Delete(IEnumerable<int> layerIndices,Boolean quiet)
Deletes layers.
Delete(Layer layer,Boolean quiet)
Deletes layer.
Delete(Layer layer)
Deletes layer.
Delete(Guid layerId,Boolean quiet)
Deletes layer.
Delete(Int32 layerIndex,Boolean quiet)
Deletes layer.
Delete(T item)
Deletes an item. Items that are deleted are still keeping their space, but the 'IsDeleted' flag is checked.
Duplicate(IEnumerable<int> layerIndices,Boolean duplicateObjects,Boolean duplicateSublayers)
Duplicates, or copies, one or more layers. Duplicated layers are added to the document.
Duplicate(Int32 layerIndex,Boolean duplicateObjects,Boolean duplicateSublayers)
Duplicates, or copies, a layer. Duplicated layers are added to the document.
Find(Guid layerId,Boolean ignoreDeletedLayers,Int32 notFoundReturnValue)
Finds a layer with a matching ID.
Find(Guid layerId,Boolean ignoreDeletedLayers)
Finds a layer with a matching ID.
Find(Guid parentId,String layerName,Boolean ignoreDeletedLayers)
Finds a layer with a given name and matching parent ID.
Find(Guid parentId,String layerName,Int32 notFoundReturnValue)
Finds a layer with a given name and matching parent ID.
Find(String layerName,Boolean ignoreDeletedLayers)
Finds the layer with a given name. If multiple layers exist that have the same name, the first match layer index will be returned.
Deleted layers have no name.
FindByFullPath(String layerPath,Boolean ignoreDeletedLayers)
FindByFullPath(String layerPath,Int32 notFoundReturnValue)
Searches for a layer using the fully qualified name, that includes ancestors.
Deleted layers have no name.
FindId(Guid id)
Uses the guid to find a model component. Deleted objects cannot be found by id. The guid is the value that is stored in the .Id property. In a single document, no two active objects have the same guid. If an object is replaced with a new object, then the guid persists. For example, if the _Move command moves an object, then the moved object inherits its guid from the starting object. If the Copy command copies an object, then the copy gets a new guid. This guid persists through file saving/opening operations. This function will not find grip objects.
FindIndex(Int32 index)
Retrieves a Layer object based on Index. This search type of search is discouraged. We are moving towards using only IDs for all tables.
FindName(String layerName,Int32 startIndex)
Finds the next layer that has an index equal or higher than the searched value.
Search in case-insensitive.
FindName(String layerName)
Finds the layer with a given name. If multiple layers exist that have the same name, the first match layer index will be returned.
Deleted layers have no name.
The default layer is NOT included in the search. If required, use the overload with startIndex input.
FindNameHash(NameHash nameHash)
Finds a Layer given its name hash.
FindNext(Int32 index,String layerName,Boolean ignoreDeletedLayers)
FindNext(Int32 index,String layerName)
Use FindName(name, index).
ForceLayerVisible(Guid layerId)
Makes a layer and all of its parent layers visible.
ForceLayerVisible(Int32 layerIndex)
Makes a layer and all of its parent layers visible.
GetEnumerator()
GetEnumerator()
Returns the enumerator that yields all items.
GetSelected(out List<int> layerIndices)
Returns the indices of layers that are selected on the Layer user interface.
GetSorted()
Gets an array of layer indices that are sorted by the values of <b>Layer.SortIndex</b> .
GetUnusedLayerName()
Gets the next unused layer name used as default when creating new layers.
GetUnusedLayerName(Boolean ignoreDeleted)
Gets the next unused layer name used as default when creating new layers.
Modify(Layer newSettings,Guid layerId,Boolean quiet)
Modifies layer settings.
Modify(Layer newSettings,Int32 layerIndex,Boolean quiet)
Modifies layer settings.
Purge(Guid layerId,Boolean quiet)
Deletes a layer and all geometry objects on a layer.
Purge(Int32 layerIndex,Boolean quiet)
Deletes a layer and all geometry objects on a layer
Select(IEnumerable<int> layerIndices,Boolean bDeselect)
Selects layers in the Layer user interface.
SetCurrentLayerIndex(Int32 layerIndex,Boolean quiet)
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted.
Sort(IEnumerable<int> layerIndices)
Updates the layer sort order
SortByLayerName(Boolean bAscending)
Sort layers, in the layer table, by their name in either ascending or descending order. This function sorts layers in the same manner as Rhino's Layers panel.
Undelete(Int32 layerIndex)
Undeletes a layer that has been deleted by DeleteLayer().
UndoModify(Guid layerId,UInt32 undoRecordSerialNumber)
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.
UndoModify(Guid layerId)
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.
UndoModify(Int32 layerIndex,UInt32 undoRecordSerialNumber)
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.
UndoModify(Int32 layerIndex)
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.
