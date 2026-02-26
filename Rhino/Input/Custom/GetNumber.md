# GetNumber

GetNumber
GetNumber class
Used to get double precision numbers.
**Inheritence: Rhino.Input.Custom.GetBaseClass→GetNumber**


### Derived Classes:

Namespace: Rhino.Input.Custom

## Constructors (2)

GetBaseClass()
Initializes a new instance of the GetBaseClass class
GetNumber()
Create a new GetNumber.

## Methods (71)

AcceptColor(Boolean enable)
If you want to allow the user to be able to type in a color r,g,b or name during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptColor(true) before calling GetPoint()/GetObject(). If the user chooses to type in a color, then the result code GetResult.Color is returned and you can use RhinoGet.Color() to get the value of the color. If the get accepts points, then the user will not be able to type in r,g,b colors but will be able to type color names.
AcceptCustomMessage(Boolean enable)
AcceptEnterWhenDone(Boolean enable)
There are instances of RhinoGet that prompt with "Press Enter when Done." yet do not call AcceptNothing(). On the Mac, these instances need an additional call to AcceptEnterWhenDone() so the GetPointOptions dialog can correctly enable the Done button.
AcceptNothing(Boolean enable)
If you want to allow the user to be able to press enter in order to skip selecting a something in GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptNothing( True ) beforehand.
AcceptNumber(Boolean enable,Boolean acceptZero)
If you want to allow the user to be able to type in a number during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptNumber() beforehand. If the user chooses to type in a number, then the result code GetResult.Number is returned and you can use RhinoGet.Number() to get the value of the number. If you are using GetPoint and you want "0" to return (0,0,0) instead of the number zero, then set acceptZero = false.
AcceptPoint(Boolean enable)
If you want to allow the user to be able to type in a point then call AcceptPoint(true) before calling GetPoint()/GetObject(). If the user chooses to type in a number, then the result code GetResult.Point is returned and you can use RhinoGet.Point() to get the value of the point.
AcceptString(Boolean enable)
If you want to allow the user to be able to type in a string during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptString(true) before calling GetPoint()/GetObject(). If the user chooses to type in a string, then the result code GetResult.String is returned and you can use RhinoGet.String() to get the value of the string.
AcceptUndo(Boolean enable)
If you want to allow the user to have an 'undo' option in GetPoint.Get(), GetObject.GetObjects(), etc., then call AcceptUndo(true) beforehand.
AddOption(LocalizeStringPair optionName, LocalizeStringPair optionValue,Boolean hiddenOption)
Adds a command line option.
AddOption(LocalizeStringPair optionName, LocalizeStringPair optionValue)
Adds a command line option.
AddOption(LocalizeStringPair optionName)
Adds a command line option.
AddOption(String englishOption,String englishOptionValue,Boolean hiddenOption)
Adds a command line option.
AddOption(String englishOption,String englishOptionValue)
Adds a command line option.
AddOption(String englishOption)
Adds a command line option.
AddOptionColor(LocalizeStringPair optionName, ref OptionColor colorValue,String prompt)
Add a command line option to get colors and automatically save the value.
AddOptionColor(LocalizeStringPair optionName, ref OptionColor colorValue)
Add a command line option to get colors and automatically save the value.
AddOptionColor(String englishName, ref OptionColor colorValue,String prompt)
Add a command line option to get colors and automatically save the value.
AddOptionColor(String englishName, ref OptionColor colorValue)
Add a command line option to get colors and automatically save the value.
AddOptionDouble(LocalizeStringPair optionName, ref OptionDouble numberValue,String prompt)
Adds a command line option to get numbers and automatically saves the value.
AddOptionDouble(LocalizeStringPair optionName, ref OptionDouble numberValue)
Adds a command line option to get numbers and automatically save the value.
AddOptionDouble(String englishName, ref OptionDouble numberValue,String prompt)
Adds a command line option to get numbers and automatically save the value.
AddOptionDouble(String englishName, ref OptionDouble numberValue)
Adds a command line option to get numbers and automatically save the value.
AddOptionEnumList(String englishOptionName, T defaultValue, T[] include)
Adds a choice of enumerated values as list option. Allows to include only some enumerated values.
AddOptionEnumList(String englishOptionName, T defaultValue)
Adds a choice of enumerated values as list option
AddOptionEnumSelectionList(String englishOptionName, IEnumerable<T> enumSelection,Int32 listCurrentIndex)
Adds a list of enumerated values as option list. Use enumSelection[go.Option.CurrentListOptionIndex] to retrieve selection.
AddOptionInteger(LocalizeStringPair optionName, ref OptionInteger intValue,String prompt)
Adds a command line option to get integers and automatically save the value.
AddOptionInteger(LocalizeStringPair optionName, ref OptionInteger intValue)
Adds a command line option to get integers and automatically save the value.
AddOptionInteger(String englishName, ref OptionInteger intValue,String prompt)
Adds a command line option to get integers and automatically save the value.
AddOptionInteger(String englishName, ref OptionInteger intValue)
Adds a command line option to get integers and automatically save the value.
AddOptionList(LocalizeStringPair optionName, IEnumerable<LocalizeStringPair> listValues,Int32 listCurrentIndex)
Adds a command line list option.
AddOptionList(String englishOptionName, IEnumerable<string> listValues,Int32 listCurrentIndex)
Adds a command line list option.
AddOptionToggle(LocalizeStringPair optionName, ref OptionToggle toggleValue)
Adds a command line option to toggle a setting.
AddOptionToggle(String englishName, ref OptionToggle toggleValue)
Adds a command line option to toggle a setting.
ClearCommandOptions()
Clear all command options.
ClearDefault()
Clears any defaults set using SetDefaultPoint, SetDefaultNumber, SetDefaultString, or SetCommandPromptDefault.
Color()
Gets a color if Get*() returns GetResult.Color.
CommandResult()
Helper method for getting command result value from getter results.
CustomMessage()
Dispose()
Dispose(Boolean disposing)
EnableTransparentCommands(Boolean enable)
Control the availability of transparent commands during the get.
Get()
Call to get a number.
GetSelectedEnumValue()
Returns the selected enumerated value. Use this in combination with <b>AddOptionEnumList{T}(string, T)</b> .
This must be called directly after having called a Get method, and having obtained a value.
GetSelectedEnumValueFromSelectionList(IEnumerable<T> selectionList)
Returns the selected enumerated value by looking at the list of values from which to select. Use this in combination with <b>AddOptionEnumSelectionList{T}</b>
GotDefault()
Returns True if user pressed Enter to accept a default point, number, or string set using SetDefaultPoint, SetDefaultNumber, or SetDefaultString.
IsValidOptionName(String optionName)
Test a string to see if it can be used as an option name in any of the AddOption...() functions.
IsValidOptionValueName(String optionValueName)
Test a string to see if it can be used as an option value name in the AddOption, AddOptionToggle, AddOptionList functions.
Line2d()
Returns two points defining the location in the view window of the 2d line selected in GetPoint::Get2dLine().
(0,0) = upper left corner of window.
Number()
Gets a number if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.Number.
Option()
OptionIndex()
PickRectangle()
If the get was a GetObjects() and the mouse was used to select the objects, then the returned rectangle has left < right and top < bottom. This rectangle is the Windows GDI screen coordinates of the picking rectangle. RhinoViewport.GetPickXform( pick_rect, pick_xform ) will calculate the picking transformation that was used. In all other cases, left=right=top=bottom=0;
Point()
Gets a point if Get*() returns GetResult.Point.
Point2d()
Returns location in view of point in selected in GetPoint::Get() or GetPoint::Get2dPoint(). (0,0) = upper left corner of window.
PostCustomMessage(Object messageData)
Rectangle2d()
Returns the location in the view of the 2d rectangle selected in GetPoint::Get2dRectangle(). rect.left < rect.right and rect.top < rect.bottom (0,0) = upper left corner of window.
Result()
Returns result of the Get*() call.
SetCommandPrompt(String prompt)
Sets prompt message that appears in the command prompt window.
SetCommandPromptDefault(String defaultValue)
Sets message that describes what default value will be used if the user presses enter. This description appears in angle brackets <> in the command prompt window. You do not need to provide a default value description unless you explicitly enable AcceptNothing.
SetDefaultColor(Color defaultColor)
Sets a color as default value that will be returned if the user presses ENTER key during the get.
SetDefaultInteger(Int32 defaultValue)
Sets a number as default value that will be returned if the user presses ENTER key during the get.
SetDefaultNumber(Double defaultNumber)
Sets a number as default value that will be returned if the user presses ENTER key during the get.
SetDefaultPoint(Point3d point)
Sets a point as default value that will be returned if the user presses the ENTER key during the get.
SetDefaultString(String defaultValue)
Sets a string as default value that will be returned if the user presses ENTER key during the get.
SetLowerLimit(Double lowerLimit,Boolean strictlyGreaterThan)
Sets a lower limit on the number that can be returned. By default there is no lower limit.
SetOptionVaries(Int32 optionIndex,Boolean varies)
Sets a command line option value to print "Varies" instead of the regular value.
SetUpperLimit(Double upperLimit,Boolean strictlyLessThan)
Sets an upper limit on the number that can be returned. By default there is no upper limit.
SetWaitDuration(Int32 milliseconds)
Sets the wait duration (in milliseconds) of the getter. If the duration passes without the user making a decision, the GetResult.Timeout code is returned.
StringResult()
Gets a string if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.String.
Vector()
Gets a direction if Get*() returns GetResult.Point (Set by some digitizers, but in general it's (0,0,0).
View()
Gets a view the user clicked in during GetPoint.Get(), GetObject.GetObjects(), etc.
