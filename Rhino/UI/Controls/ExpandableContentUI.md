# ExpandableContentUI

ExpandableContentUI
ExpandableContentUI class
This class extends ContentUI to represent the default user interface which the RDK provides for a content.This is the UI created by the default implementation of CRhRdkCoreContent::CreateUI(). The main feature of this implementation is a 'holder' containing one or more expandable 'sections' (AKA 'roll-ups').
**Inheritence: Rhino.UI.Controls.ContentUI→ExpandableContentUI**


### Derived Classes:

Namespace: Rhino.UI.Controls

## Constructors (1)

ContentUI(IntPtr pContentUI)
ContentUI constructor

## Properties (1)

CppPointer

## Methods (8)

AddSection(ICollapsibleSection pSection, IRdkViewModel vm)
Add a section to the UI with a custom controller. Called \e before Create().
AddSection(ICollapsibleSection pSection)
Add a section to the UI. Called \e before Create(). A generic controller is attached.
ContentUIHolder()
Returns the holder that contains the UI sections, if this is an expandable content UI with sections inside holders. Returns None for custom UIs.
Dispose()
EditorUuid()
Get the unique identifier of the editor that the UI is being displayed in.
IsCreated()
Returns True if the UI is created, else false
IsShown()
Returns True if the UI is being shown, else false
Uuid()
Get the unique identifier of the UI.

## Fields (1)

m_cpp
