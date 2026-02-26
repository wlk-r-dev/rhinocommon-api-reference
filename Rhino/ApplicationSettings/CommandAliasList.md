# CommandAliasList

CommandAliasList
CommandAliasList class
Contains static methods and properties to access command aliases.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

CommandAliasList()
Initializes a new instance of the CommandAliasList class

## Properties (1)

Count
Returns the number of command alias in Rhino.

## Methods (10)

Add(String alias,String macro)
Adds a new command alias to Rhino.
Clear()
Removes all aliases from the list.
Delete(String alias)
Deletes an existing command alias from Rhino.
GetDefaults()
Constructs a dictionary containing as keys the default names and as value the default macro.
The returned dictionary contains a copy of the settings.
GetMacro(String alias)
Returns the macro of a command alias.
GetNames()
Returns a list of command alias names.
IsAlias(String alias)
Verifies that a command alias exists in Rhino.
IsDefault()
Computes a value indicating if the current alias list is the same as the default alias list.
SetMacro(String alias,String macro)
Modifies the macro of a command alias.
ToDictionary()
Constructs a new dictionary that contains: as keys all names and as values all macros.
Modifications to this dictionary do not affect any Rhino command alias.
