# InternalRdkViewModelFactory

InternalRdkViewModelFactory
InternalRdkViewModelFactory class
**Inheritence: Rhino.UI.Controls.FactoryBase→InternalRdkViewModelFactory**

Derived Classes: ThumbnailViewModelFactory
Namespace: Rhino.UI.Controls

## Constructors (1)

InternalRdkViewModelFactory()
Initializes a new instance of the InternalRdkViewModelFactory class

## Methods (3)

Get(Guid id)
Override this method to return a new instance of your class for the given ID
Register()
Call this function during startup of current assembly to load classes with factory creation support are registed
Register(PlugIn plugin)
Call this function during the startup of your plug-in to ensure that all classes that support factory creation are registed
