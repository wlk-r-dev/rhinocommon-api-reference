# FactoryBase

FactoryBase
FactoryBase class
Base class for CollapsibleSection and ViewModel factories used by the RDK UI
Derived Classes: CollapsibleSectionImpl.Factory, InternalRdkViewModelFactory
Namespace: Rhino.UI.Controls

## Methods (3)

Get(Guid id)
Override this method to return a new instance of your class for the given ID
Register()
Call this function during startup of current assembly to load classes with factory creation support are registed
Register(PlugIn plugin)
Call this function during the startup of your plug-in to ensure that all classes that support factory creation are registed
