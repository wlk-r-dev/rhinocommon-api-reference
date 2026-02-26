# RhinoDocUndoRecord

Rhino
/
RhinoDocUndoRecord
RhinoDocUndoRecord class
This helper class manages calls to RhinoDoc.BeginUndoRecord and RhinoDoc.UndoRecord. Use this if you are modifying a document from some modeless user interface. Do not use this if you are just writing Rhino commands. ALWAYS call Dispose on this class. It is best if the class is placed in a using block so Dispose will be called for you.

### Derived Classes:

Namespace: Rhino

## Constructors (2)

RhinoDocUndoRecord(RhinoDoc doc, string description)
Begin a RhinoDoc undo record.
RhinoDocUndoRecord(uint docRuntimeSerialNumber, string description)
Begin a RhinoDoc undo record.

## Methods (1)

Dispose()
IDisposable implementaton
