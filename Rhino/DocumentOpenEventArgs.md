# DocumentOpenEventArgs

Rhino
/
DocumentOpenEventArgs
DocumentOpenEventArgs class
Provides document information for RhinoDoc events.
**Inheritence: EventArgs→Rhino.DocumentEventArgs→DocumentOpenEventArgs**


### Derived Classes:

Namespace: Rhino

## Properties (6)

Document
Gets the document for this event. This field might be null.
DocumentId
Gets the document Id of the document for this event.
DocumentSerialNumber
Gets the uniques document serial number for this event
FileName
Name of file being opened.
Merge
True if file is being merged into the current document. This occurs during the "Import" command.
Reference
True if file is opened as a reference file.
