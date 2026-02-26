# ShortcutKeySettings

ShortcutKeySettings
ShortcutKeySettings class
Contains static methods and properties to control keyboard shortcut keys

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

ShortcutKeySettings()
Initializes a new instance of the ShortcutKeySettings class

## Methods (8)

GetDefaults()
Get all the default shortcuts registered with Rhino
GetLabel(ShortcutKey key)
Get the macro label associated with a given keyboard shortcut
GetMacro(ShortcutKey key)
Get macro associated with a given keyboard shortcut
GetShortcuts()
Get all shortcuts registered with Rhino
IsAcceptableKeyCombo(KeyboardKey key,ModifierKey modifier)
Is a key plus modifier combination one that can be used with Rhino
SetMacro(KeyboardKey key,ModifierKey modifier,String macro)
Set a macro for a given key and modifier combination
SetMacro(ShortcutKey key,String macro)
Set macro associated with a keyboard shortcut
Update(IEnumerable<KeyboardShortcut> shortcuts,Boolean replaceAll)
Add or modify shortcuts with a list or KeyboardShortcut elements
