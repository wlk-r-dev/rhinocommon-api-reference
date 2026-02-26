# RenderContentKindList

RenderContentKindList
RenderContentKindList class
Models a collection of kinds.

### Derived Classes:

Namespace: Rhino.Render

## Constructors (3)

RenderContentKindList()
Construct an empty kind list
RenderContentKindList(IntPtr pRdkRenderContentKindList)
Construct from native pointer - internal use only.
RenderContentKindList(RenderContentKindList kind_list)
Construct a kind list from another.

## Properties (1)

CppPointer

## Methods (5)

Add(RenderContentKind kind)
Add a kind to a kind list.
Contains(RenderContentKind kind)
Query whether or not the collection contains a particular kind designation.
Count()
The number of kinds in the collection
Dispose()
Dispose a kind list.
SingleKind()
The single kind in the list. If the list does not contain exactly one kind, returns 'None'.
