# SelectionFilterSettings

SelectionFilterSettings
SelectionFilterSettings class
Selection filter settings restrict any selection mode (SelWindow, SelCrossing, SelAll, etc.) to specified object types. Note, selection filter settings are not persistent.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

SelectionFilterSettings()
Initializes a new instance of the SelectionFilterSettings class

## Properties (4)

Enabled
Enables or disables the global object selection filter.
GlobalGeometryFilter
The global geometry type filter controls which types of geometry will be filtered. Note, the filter can be a bitwise combination of multiple object types.
OneShotGeometryFilter
The one-shot geometry type filter controls which types of geometry will be filtered for one selection. Note, the filter can be a bitwise combination of multiple object types.
SubObjectSelect
Enables or disabled sub-object selection.

## Methods (4)

GetCurrentState()
Gets the current settings of the application.
GetDefaultState()
Gets the factory settings of the application.
RestoreDefaults()
Commits the default settings as the current settings.
UpdateFromState(SelectionFilterSettingsState state)
Sets all settings to a particular defined joined state.
