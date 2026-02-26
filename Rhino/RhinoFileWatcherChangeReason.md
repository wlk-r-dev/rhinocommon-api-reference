# RhinoFileWatcherChangeReason

Rhino
/
RhinoFileWatcherChangeReason
RhinoFileWatcherChangeReason enum
Passed to IRhinoFileEventWatcher::Changed when a change event is raised.

### Derived Classes:

Namespace: Rhino
Values (4)
Created = 1
The creation of a file or folder.
Deleted = 2
The deletion of a file or folder.
Changed = 4
The change of a file or folder. The types of changes include: changes to size, attributes, security settings, last write, and last access time.
Renamed = 3
The renaming of a file or folder.
