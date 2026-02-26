# ThumbnailViewModelFactory

ThumbnailViewModelFactory
ThumbnailViewModelFactory class
**Inheritence: Rhino.UI.Controls.FactoryBase→Rhino.UI.Controls.InternalRdkViewModelFactory→ThumbnailViewModelFactory**


### Derived Classes:

Namespace: Rhino.UI.Controls.ThumbnailUI

## Constructors (2)

InternalRdkViewModelFactory()
Initializes a new instance of the InternalRdkViewModelFactory class
ThumbnailViewModelFactory()

## Methods (4)

Get(Guid id)
Get(Guid id)
Override this method to return a new instance of your class for the given ID
Register()
Call this function during startup of current assembly to load classes with factory creation support are registed
Register(PlugIn plugin)
Call this function during the startup of your plug-in to ensure that all classes that support factory creation are registed
