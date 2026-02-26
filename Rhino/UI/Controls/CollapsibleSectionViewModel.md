# CollapsibleSectionViewModel

CollapsibleSectionViewModel
CollapsibleSectionViewModel class
Derive from this class to implement your own view model that wraps around a built in implementation of IRdkViewModel. Use GetData etc to implement your properties.
**Inheritence: Rhino.UI.Controls.IRdkViewModel→CollapsibleSectionViewModel**


### Derived Classes:

Namespace: Rhino.UI.Controls

## Constructors (1)

CollapsibleSectionViewModel(ICollapsibleSection section)
Construct from your section - the view model should be a member of the section

## Properties (1)

CppPointer

## Methods (7)

Commit(Guid uuidDataType)
Commit(Guid uuidDataType)
Discard(Guid uuidDataType)
Discard(Guid uuidDataType)
GetData(Guid uuidDataType,Boolean bForWrite,Boolean bAutoChangeBracket)
Call for an interface to data
GetData(Guid uuidDataType,Boolean bForWrite,Boolean bAutoChangeBracket)
UndoHelper(String description)
Helper function to ease the use of undo records
