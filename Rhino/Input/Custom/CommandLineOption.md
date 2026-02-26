# CommandLineOption

CommandLineOption
CommandLineOption class

### Derived Classes:

Namespace: Rhino.Input.Custom

## Properties (8)

CurrentListOptionIndex
CurrentNumericValue
CurrentToggleValue
EnglishName
The English command option name
Index
LocalName
The localized command option name
OptionType
The type of this command line option
StringOptionValue
Assigned by RhinoGet.Get if an option value is specified in a script or by a command window control.

## Methods (4)

IsValidOptionName(String optionName)
Test a string to see if it can be used as an option name in any of the RhinoGet::AddCommandOption...() functions.
IsValidOptionValueName(String optionValue)
Test a string to see if it can be used as an option value in RhinoGet::AddCommandOption, RhinoGet::AddCommandOptionToggle, or RhinoGet::AddCommandOptionList.
ListOptions(Boolean english)
If this OptionType is a list, then the option should contain a list of values that the user can pick from.
ToggleValues(Boolean english,String offValue,String onValue)
