# RenderContentCollection

RenderContentCollection
RenderContentCollection class
A collection of Render content

### Derived Classes:

Namespace: Rhino.Render

## Constructors (2)

RenderContentCollection()
Construct an empty collection of RenderContent objects
RenderContentCollection(IntPtr nativePtr)
Internal function to create collection from native pointer

## Properties (1)

CppPointer
Internal function to get native pointer

## Methods (19)

Add(RenderContentCollection collection)
Add an array of non-const contents to the collection.
Append(RenderContent content)
Append a RenderContent to the collection
Clear()
Clear the collection.
ContentAt(Int32 index)
Content at index
ContentNeedsPreviewThumbnail(RenderContent c,Boolean includeChildren)
To be documented
Count()
The number of items in the collection.
Dispose()
Dispose function for RenderContentCollection
Find_Sel(Guid uuid)
TODO
FirstTag()
Gets the first tag
GetEnumerator()
GetFilterContentByUsage()
Gets usage filter type for collection
GetForcedVaries()
See SetForcedVaries
GetSearchPattern()
See SetSearchPattern
Iterator()
Gets an iterator for the collection
NextTag()
Call FirstTag first - this gets the next tag
Remove(RenderContentCollection collection)
Remove an array of contents from the collection.
Set(RenderContentCollection collection)
Set an array of const contents as the collection.
SetForcedVaries(Boolean b)
Set the collection to 'varies'. Only valid if the collection is a 'selection' collection. Useful for clients that only support single content selections.
SetSearchPattern(String pattern)
Sets a search pattern for filtering contents. This is not actually used by the iterator, but is stored for use by any UI that wants to filter contents based on a search string by using the function RhRdkCheckSearchPattern()
