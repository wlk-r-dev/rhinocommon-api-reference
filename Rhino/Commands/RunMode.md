# RunMode

RunMode
RunMode enum
Provides enumerated constants for a command running mode. This is currently interactive or scripted.

### Derived Classes:

Namespace: Rhino.Commands
Available since: 5.0
Values (2)
Interactive = 0
Can use dialogs for input. Must use message boxes to report serious error conditions.
Scripted = 1
All input must come from command line, GetPoint, GetObject, GetString, etc. Must use message boxes to report serious error conditions. Script mode gets used when a command is run with a hyphen (-) prefix.
