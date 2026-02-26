# IRhinoDocObserver

Rhino
/
IRhinoDocObserver
IRhinoDocObserver interface
Implement this interface if you are a modeless interface to aid in handling multiple document implementations

### Derived Classes:

Namespace: Rhino

## Methods (2)

ActiveRhinoDocChanged(RhinoDocObserverArgs e)
In Windows Rhino this will mean a new document has been created or opened. In Mac Rhino this can mean the same thing as well it can indicate switching from one active open document to another.
RhinoDocClosed(RhinoDocObserverArgs e)
When a document is closed
