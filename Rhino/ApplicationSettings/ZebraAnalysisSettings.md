# ZebraAnalysisSettings

ZebraAnalysisSettings
ZebraAnalysisSettings class
Contains static methods and properties to modify Zebra analysis-related commands.

### Derived Classes:

Namespace: Rhino.ApplicationSettings
Available since: 7.8

## Constructors (1)

ZebraAnalysisSettings()
Initializes a new instance of the ZebraAnalysisSettings class

## Properties (4)

ShowIsoCurves
Get or sets the display of surface isocurves.
StripeColor
Gets or sets the stripe color.
StripeThickness
Gets or sets the stripe thickness, where 0 = thinnest and 6 = thickest.
VerticalStripes
Set to True for vertical stripes, or False for horizontal stripes.

## Methods (4)

GetCurrentState()
Gets the current settings of the application.
GetDefaultState()
Gets the factory settings of the application.
RestoreDefaults()
Commits the default settings as the current settings.
UpdateFromState(ZebraAnalysisSettingsState state)
Sets all settings to a particular defined joined state.
