# ObjectPropertiesPageEventArgs

ObjectPropertiesPageEventArgs
ObjectPropertiesPageEventArgs class

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

ObjectPropertiesPageEventArgs(ObjectPropertiesPage page)
Used by <b>ObjectPropertiesPage</b> to notify the page when updating, modifying or determining if the page should be included in the navigation bar

## Properties (9)

DocRuntimeSerialNumber
Document containing the objects and views
Document
Document containing the objects and views
EventRuntimeSerialNumber
Gets the runtime serial number.
ObjectCount
Objects
Return a list of Rhino objects to be processed by this object properties page
ObjectTypes
Page
The page sending these arguments
View
Active view
Viewport
Active viewport

## Methods (6)

GetObjects()
Get selected objects of a given type
GetObjects(ObjectType filter)
Get selected objects that match a given filter
IncludesObjectsType()
Return True if any of the selected objects match the given type
IncludesObjectsType(ObjectType objectTypes,Boolean allMustMatch)
IncludesObjectsType(ObjectType objectTypes)
IncludesObjectsType(Boolean allMustMatch)
Return True if any of the selected objects match the given type
