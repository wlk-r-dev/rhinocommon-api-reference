# EdgeAnalysisSettings

EdgeAnalysisSettings
EdgeAnalysisSettings class
Contains static methods and properties to modify the visibility of edges in edge-related commands.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

EdgeAnalysisSettings()
Initializes a new instance of the EdgeAnalysisSettings class

## Properties (2)

ShowEdgeColor
Gets or sets a color used to enhance display edges in commands like _ShowEdges and _ShowNakedEdges.
ShowEdges
Gets or sets a value referring to the group of edges that are targeted.
0 = all.
1 = naked.
2 = non-manifold.

## Methods (4)

GetCurrentState()
Gets the current settings of the application.
GetDefaultState()
Gets the factory settings of the application.
RestoreDefaults()
Commits the default settings as the current settings.
UpdateFromState(EdgeAnalysisSettingsState state)
Sets all settings to a particular defined joined state.
