# LOC

LOC
LOC class
Used a placeholder which is used by LocalizationProcessor application to create contextId mapped localized strings.

### Derived Classes:

Namespace: Rhino.UI

## Constructors (1)

LOC()
Initializes a new instance of the LOC class

## Methods (9)

COMMANDNAME(String english)
Command names that need to be localized should call this function. The COMMANDNAME function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COMMANDNAME and builds a record for each command name for the translators that can be used by developers in a commands overridden Rhino.Commands.Command.LocalName which should call Rhino.UI.Localization.LocalizeCommandName(EnglishName)
CON(String english,Int32 contextid)
DO NOT use this function, it is a trap to determine where context IDs have been copied from other, already extracted, strings.
CON(String english,Object assemblyFromObject)
Command option name strings that need to be localized should call this function. The CON function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.CON. The function is then replaced with a call to Localization.LocalizeCommandOptionName using a unique context ID.
CON(String english)
Command option name strings that need to be localized should call this function. The CON function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.CON. The function is then replaced with a call to Localization.LocalizeCommandOptionName using a unique context ID.
COV(String english,Object assemblyFromObject)
Command option name strings that need to be localized should call this function. The COV function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COV. The function is then replaced with a call to Localization.LocalizeCommandOptionValue using a unique context ID.
COV(String english)
Command option name strings that need to be localized should call this function. The COV function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COV. The function is then replaced with a call to Localization.LocalizeCommandOptionValue using a unique context ID.
STR(String english,Int32 contextid)
DO NOT use this function, it is a trap to determine where context IDs have been copied from other, already extracted, strings.
STR(String english,Object assemblyOrObject)
Similar to <b>string.Format(string, object)</b> function.
STR(String english)
Strings that need to be localized should call this function. The STR function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.STR. The function is then replaced with a call to Localization.LocalizeString using a unique context ID.
