# HistorySettings

HistorySettings
HistorySettings class
Provides static (Shared in Vb.Net) properties to modify Rhino History settings.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

HistorySettings()
Initializes a new instance of the HistorySettings class

## Properties (5)

BrokenRecordWarningEnabled
Displays a warning dialog when an action is taken that breaks the link between the output and input objects.
ObjectLockingEnabled
When history object locking is enabled, objects with history on them act as if they were locked and the only way to modify these objects is to edit their inputs.
RecordingEnabled
When history recording is enabled, new objects keep a record of how they were constructed so that they can be updated if an input object changes.
RecordNextCommand
Enable history recording until the end of the next command
UpdateEnabled
When history update is enabled, dependent objects are automatically updated when an antecedent is modified.
