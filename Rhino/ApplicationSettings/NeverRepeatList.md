# NeverRepeatList

NeverRepeatList
NeverRepeatList class
Contains static methods and properties relating to the list of commands that are never repeated.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

NeverRepeatList()
Initializes a new instance of the NeverRepeatList class

## Properties (1)

UseNeverRepeatList
Only use the list if somebody modifies it via CRhinoAppSettings::SetDontRepeatCommands(). Return value of True means CRhinoCommand don't repeat flags will be ignored and the m_dont_repeat_list will be used instead. False means the individual CRhinoCommands will determine if they are repeatable.

## Methods (2)

CommandNames()
The list of commands to not repeat.
SetList(String[] commandNames)
Puts the command name tokens in m_dont_repeat_list.
