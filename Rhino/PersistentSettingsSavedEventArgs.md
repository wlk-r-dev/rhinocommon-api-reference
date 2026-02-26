# PersistentSettingsSavedEventArgs

Rhino
/
PersistentSettingsSavedEventArgs
PersistentSettingsSavedEventArgs class
Event argument passed to the Rhino.PlugIns.PlugIn.SettingsSaved event.
**Inheritence: EventArgs→PersistentSettingsSavedEventArgs**


### Derived Classes:

Namespace: Rhino

## Properties (2)

PlugInSettings
The old PlugIn settings
SavedByThisRhino
Will be True if this instance of Rhino is writing the settings file or False if a different instance of Rhino has modified the settings file.

## Methods (1)

CommandSettings(String englishCommandName)
The new command settings
