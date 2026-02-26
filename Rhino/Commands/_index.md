# Rhino.Commands

## Types (12)

- [[Command]] — Defines a base class for all commands. This class is abstract.
- [[CommandEventArgs]]
- [[CommandStyleAttribute]] — Decorates <b>Command</b> to provide styles.
- [[CustomUndoEventArgs]] — Argument package that is passed to a custom undo delegate
- [[MostRecentCommandDescription]] — Stores the macro and display string of the most recent command.
- [[Result]] — Defines enumerated constant values for several command result types.
- [[RunMode]] — Provides enumerated constants for a command running mode. This is currently interactive or scripted.
- [[SelCommand]] — For adding nestable whole object and subobject selection commands, derive your command from SelCommand and override the 
- [[Style]] — Defines bitwise mask flags for different styles of commands, such as  <b>Style.Hidden</b> or <b>Style.DoNotRepeat</b> .
- [[TransformCommand]]
- [[UndoRedoEventArgs]]
- [[RunCommandDelegate]]
