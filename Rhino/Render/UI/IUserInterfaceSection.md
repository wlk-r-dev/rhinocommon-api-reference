# IUserInterfaceSection

IUserInterfaceSection
IUserInterfaceSection interface
Implement this interface in your user control to get UserInterfaceSection event notification.

### Derived Classes:

Namespace: Rhino.Render.UI

## Properties (1)

Hidden
Return True if the section should be hidden, else return false.

## Methods (2)

OnUserInterfaceSectionExpanding(UserInterfaceSection userInterfaceSection,Boolean expanding)
The UserInterfaceSection object that called this interface method.
UserInterfaceDisplayData(UserInterfaceSection userInterfaceSection, RenderContent[] renderContentList)
Called by UserInterfaceSection when the selected content changes or a content field property value changes.
